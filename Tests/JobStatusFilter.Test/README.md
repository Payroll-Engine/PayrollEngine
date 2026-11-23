# JobStatusFilter.Test

Regression test for the **job status filter of the result queries**
([Backend #15](https://github.com/Payroll-Engine/PayrollEngine.Backend/issues/15)).

A result query with a `jobStatus` filter must return only results of jobs with
exactly this status. The defective filter `JobStatus & @jobStatus = JobStatus`
evaluates a bitwise subset on the sequential `PayrunJobStatus` values:

| Requested status | Correct match | Defective match |
|:-----------------|:--------------|:----------------|
| `Complete` (3) | Complete | Draft, Release, Process, Complete |
| `Forecast` (4) | Forecast | Draft, Forecast |
| `Release` (1) | Release | Draft, Release |
| `Process` (2) | Process | Draft, Process |

Because the consolidated queries return the newest result per period, a newer
open correction job (Draft/Release/Process) replaces the last completed result.

---

## Scenario

**Tenant:** `JobStatusFilter.Test` | **Division:** `JobStatusFilterDivision` (de-CH)  
**Employee:** `lena.vogel@jobstatusfilter.test`

Five jobs for January 2024, one per job status, each with a distinct salary.
The evaluation date orders the jobs; the result creation date follows the evaluation date.

| Job | Status | Forecast | Evaluation date | WT101 Salary |
|:----|:-------|:---------|:----------------|-------------:|
| `Jan24.Complete` | Complete | — | 2024-01-10 | 1 000 |
| `Jan24.Forecast` | Forecast | `StatusCheck` | 2024-01-12 | 4 000 |
| `Jan24.Release` | Release | — | 2024-01-20 | 9 100 |
| `Jan24.Process` | Process | — | 2024-01-25 | 9 200 |
| `Jan24.Draft` | Draft | — | 2024-01-28 | 9 000 |
| `Feb24.StatusCheck` | Forecast | `StatusCheck` | 2024-02-25 | 2 000 |

The Draft job is the last legal job: an open Draft job rejects further legal jobs
of the payroll. The status check job is therefore a forecast job (`retroPayMode = None`),
which queries the January results from the database.

No cluster sets are configured, so no result cache intercepts the queries and
every query reaches the stored procedure.

---

## Assertions — `Feb24.StatusCheck`

| WT | Query | Status | Expected |
|---:|:------|:-------|---------:|
| 201 | `GetConsolidatedWageTypeResults` | Complete | **4 000** |
| 202 | `GetConsolidatedWageTypeResults` | Release | **9 100** |
| 203 | `GetConsolidatedWageTypeResults` | Process | **9 200** |
| 204 | `GetConsolidatedWageTypeResults` | Draft | 9 000 |
| 205 | `GetConsolidatedWageTypeResults` | Forecast (`StatusCheck`) | **4 000** |
| 206 | `GetConsolidatedWageTypeResults` | none | 9 000 |
| 211 | `GetWageTypeResults` (previous period) | Complete | **4 000** |
| 212 | `GetWageTypeResults` (previous period) | Forecast (`StatusCheck`) | **4 000** |
| 213 | `GetWageTypeResults` (previous period) | none | 28 300 |
| 221 | `GetConsolidatedCollectorResults` | Complete | **4 000** |
| 222 | `GetCollectorResults` (previous period) | Complete | **4 000** |
| 231 | `GetConsolidatedWageTypeCustomResults` | Complete | **4 000** |
| 232 | `GetWageTypeCustomResults` (previous period) | Complete | **4 000** |
| 241 | `GetConsolidatedCollectorCustomResults` | Complete | **4 000** |

WT204, WT206 and WT213 are controls: an exact Draft match and the unfiltered queries
must keep their behavior. The unfiltered consolidated query returns the newest job (the Draft job);
the unfiltered query of the previous period keeps the legal results, as the legal Draft job
is newer than the forecast job (see below).

The bold values are the results that a defective status filter would change. The defective
filter makes the queries return the results of the leaked jobs (Release, Process, Draft)
in addition to the requested ones, so the consolidated queries return 9 000 (the newest result,
the Draft job) and the sums of the previous period include 9 100, 9 200 and 9 000.

## Forecast jobs read their own forecast

The status check job is a forecast job named `StatusCheck`. For a forecast job the following rules apply
(`ForecastJobResults`):

- A query without forecast name uses the forecast name of the job. Only this defaulted name includes the
  jobs of the own forecast; a query with an explicit forecast name (WT205, WT212) reads as before.
- A query for the status `Complete` reads the jobs in the status `Complete` and the jobs of the own forecast
  in the status `Forecast`.
- A query without status reads the legal results in any status and the results of the own forecast in the
  status `Complete` or `Forecast`.
- Consolidated queries return the newest result (by creation date, then id) of each key.
- Range queries (not consolidated) compare per key (wage type number or collector name, plus period start)
  the legal results with the results of the forecast. The source that holds the newest result wins, and all
  results of this source remain, ordered by creation date, then id.

Applied to the January results (`Jan24.Forecast` is newer than `Jan24.Complete`, older than the other legal jobs):

| Query | Legal results | Own forecast | Newest result | Result |
|:------|:--------------|:-------------|:--------------|-------:|
| Consolidated, `Complete` (WT201, 221, 231, 241) | Complete 1 000 (10 Jan) | 4 000 (12 Jan) | forecast | 4 000 |
| Range, `Complete` (WT211, 222, 232) | Complete 1 000 (10 Jan) | 4 000 (12 Jan) | forecast | 4 000 |
| Range, no status (WT213) | 1 000 + 9 100 + 9 200 + 9 000 = 28 300 (newest: Draft, 28 Jan) | 4 000 (12 Jan) | legal | 28 300 |
| Consolidated, no status (WT206) | newest: Draft 9 000 (28 Jan) | 4 000 (12 Jan) | legal | 9 000 |

The previous-period sums for `Complete` therefore return the forecast result (4 000) instead of the
sum of both sources (5 000), and the unfiltered sum returns the legal results only (28 300). The leaked
Release, Process and Draft jobs must still not appear in the `Complete` queries.

## Stored Procedure Coverage

| Stored procedure | Covered by |
|:-----------------|:-----------|
| `GetConsolidatedWageTypeResults` | WT201–206 |
| `GetConsolidatedWageTypeCustomResults` | WT231 |
| `GetConsolidatedCollectorResults` | WT221 |
| `GetConsolidatedCollectorCustomResults` | WT241 |
| `GetWageTypeResults` | WT211–213 |
| `GetWageTypeCustomResults` | WT232 |
| `GetCollectorResults` | WT222 |
| `GetCollectorCustomResults` | — (no scripting query) |
| `GetConsolidatedPayrunResults` | — (no scripting query) |

---

## Running the Test

```cmd
cd Tests\JobStatusFilter.Test
pecmd Test.pecmd
```

## See Also

- [ConsolidatedEdge.Test](../ConsolidatedEdge.Test/) — `NoRetro` flag on consolidated results
- [ForecastPayroll.Test](../ForecastPayroll.Test/) — forecast payrun jobs
