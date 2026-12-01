# United States (Kentucky): law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Kentucky law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>


Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Kentucky, United States, which global-law reads at `united-states/kentucky/acts/`.

The law of Kentucky as a git history: one file per provision, with `git blame` and `git log` working line by line. It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law).

**Current coverage**

- Constitution of Kentucky (1891): 22 folders (`constitution-*/`), one per topical group of sections, 277 sections.
- Kentucky Revised Statutes: 459 chapters (`krs-chapter-*/`), 36624 sections, one folder per chapter and one file per section; official subchapters, subtitles and articles are read into their chapter's folder.
- Kentucky Rules of Evidence: `code/kre/`, 79 rules.

**Source.** The [Kentucky Revised Statutes](https://apps.legislature.ky.gov/law/statutes/) and the [Constitution of Kentucky](https://apps.legislature.ky.gov/law/constitution), published by the Kentucky Legislative Research Commission, one PDF per section. English. Each section's own "Effective", "History" and "Note" lines are kept.

| Folder | Chapter | Sections | In force from |
| --- | --- | ---: | --- |
| `code/krs-chapter-001/` | Kentucky Revised Statutes, Chapter 1: Boundaries | 6 | 2020-07-15 |
| `code/krs-chapter-002/` | Kentucky Revised Statutes, Chapter 2: Citizenship, Emblems, Holidays, And Time | 97 | 2026-07-15 |
| `code/krs-chapter-003/` | Kentucky Revised Statutes, Chapter 3: Grants To United States Of Lands And Rights To Acquire | 21 | 2002-03-01 |
| `code/krs-chapter-005/` | Kentucky Revised Statutes, Chapter 5: Legislative Districts | 145 | 2022-01-21 |
| `code/krs-chapter-006/` | Kentucky Revised Statutes, Chapter 6: The General Assembly | 191 | 2024-07-15 |
| `code/krs-chapter-007/` | Kentucky Revised Statutes, Chapter 7: Legislative Research Commission | 56 | 2025-06-27 |
| `code/krs-chapter-007a/` | Kentucky Revised Statutes, Chapter 7A: Government Planning And Oversight Boards | 30 | 2026-04-14 |
| `code/krs-chapter-007b/` | Kentucky Revised Statutes, Chapter 7B: Long-Term Policy Research | 9 | 2005-06-20 |
| `code/krs-chapter-008/` | Kentucky Revised Statutes, Chapter 8: Intergovernmental Cooperation | 9 | 2009-06-25 |
| `code/krs-chapter-011/` | Kentucky Revised Statutes, Chapter 11: The Governor | 66 | 2026-04-14 |
| `code/krs-chapter-011a/` | Kentucky Revised Statutes, Chapter 11A: Executive Branch Code Of Ethics | 31 | 2026-07-15 |
| `code/krs-chapter-012/` | Kentucky Revised Statutes, Chapter 12: Administrative Organization | 79 | 2026-07-15 |
| `code/krs-chapter-013a/` | Kentucky Revised Statutes, Chapter 13A: Administrative Regulations | 88 | 2026-07-15 |
| `code/krs-chapter-013b/` | Kentucky Revised Statutes, Chapter 13B: Administrative Hearings | 19 | 2026-04-09 |
| `code/krs-chapter-014/` | Kentucky Revised Statutes, Chapter 14: Department Of State | 34 | 2026-07-15 |
| `code/krs-chapter-014a/` | Kentucky Revised Statutes, Chapter 14A: Kentucky Business Entity Filing Act | 51 | 2022-07-01 |
| `code/krs-chapter-015/` | Kentucky Revised Statutes, Chapter 15: Department Of Law | 218 | 2026-07-15 |
| `code/krs-chapter-015a/` | Kentucky Revised Statutes, Chapter 15A: Justice And Public Safety Cabinet | 70 | 2026-07-15 |
| `code/krs-chapter-016/` | Kentucky Revised Statutes, Chapter 16: State Police | 116 | 2026-07-15 |
| `code/krs-chapter-017/` | Kentucky Revised Statutes, Chapter 17: Public Safety | 93 | 2026-07-15 |
| `code/krs-chapter-018a/` | Kentucky Revised Statutes, Chapter 18A: State Personnel | 117 | 2026-07-15 |
| `code/krs-chapter-021/` | Kentucky Revised Statutes, Chapter 21: Judicial Retirement | 83 | 2026-07-15 |
| `code/krs-chapter-021a/` | Kentucky Revised Statutes, Chapter 21A: Supreme Court Of Kentucky | 24 | 2023-06-29 |
| `code/krs-chapter-022a/` | Kentucky Revised Statutes, Chapter 22A: Court Of Appeals | 7 | 2003-06-24 |
| `code/krs-chapter-023a/` | Kentucky Revised Statutes, Chapter 23A: Circuit Court | 25 | 2026-07-15 |
| `code/krs-chapter-024a/` | Kentucky Revised Statutes, Chapter 24A: District Court | 47 | 2026-07-15 |
| `code/krs-chapter-026a/` | Kentucky Revised Statutes, Chapter 26A: Court Of Justice | 30 | 2024-07-15 |
| `code/krs-chapter-027a/` | Kentucky Revised Statutes, Chapter 27A: Judicial Support Agencies And Personnel | 49 | 2026-07-15 |
| `code/krs-chapter-029a/` | Kentucky Revised Statutes, Chapter 29A: Juries | 35 | 2026-07-15 |
| `code/krs-chapter-030a/` | Kentucky Revised Statutes, Chapter 30A: Court Personnel | 38 | 2024-07-15 |
| `code/krs-chapter-031/` | Kentucky Revised Statutes, Chapter 31: Department Of Public Advocacy | 44 | 2026-07-15 |
| `code/krs-chapter-031a/` | Kentucky Revised Statutes, Chapter 31A: Master Commissioners And Receivers | 7 | 2005-03-20 |
| `code/krs-chapter-032/` | Kentucky Revised Statutes, Chapter 32: Financing Of Unified State Court System | 11 | 2007-06-26 |
| `code/krs-chapter-035/` | Kentucky Revised Statutes, Chapter 35: Military Justice | 212 | 2016-07-15 |
| `code/krs-chapter-036/` | Kentucky Revised Statutes, Chapter 36: Department Of Military Affairs | 73 | 2024-04-04 |
| `code/krs-chapter-037/` | Kentucky Revised Statutes, Chapter 37: Active Militia | 34 | 1984-07-13 |
| `code/krs-chapter-038/` | Kentucky Revised Statutes, Chapter 38: National Guard | 56 | 2021-06-29 |
| `code/krs-chapter-039/` | Kentucky Revised Statutes, Chapter 39: Disaster And Emergency Services Management | 114 | 1998-07-15 |
| `code/krs-chapter-039a/` | Kentucky Revised Statutes, Chapter 39A: Statewide Emergency Management Programs | 52 | 2026-07-15 |
| `code/krs-chapter-039b/` | Kentucky Revised Statutes, Chapter 39B: Local Emergency Management Programs | 13 | 2014-07-15 |
| `code/krs-chapter-039c/` | Kentucky Revised Statutes, Chapter 39C: State Aid To Local Emergency Management Programs | 12 | 2002-07-15 |
| `code/krs-chapter-039d/` | Kentucky Revised Statutes, Chapter 39D: Continuity Of Government | 6 | 1998-07-15 |
| `code/krs-chapter-039e/` | Kentucky Revised Statutes, Chapter 39E: Implementation Of Federal Hazardous Materials Programs | 25 | 2021-06-29 |
| `code/krs-chapter-039f/` | Kentucky Revised Statutes, Chapter 39F: Local Rescue Programs -- State And Local Search And Rescue Programs | 24 | 2026-07-15 |
| `code/krs-chapter-039g/` | Kentucky Revised Statutes, Chapter 39G: Kentucky Office Of Homeland Security | 5 | 2019-06-27 |
| `code/krs-chapter-040/` | Kentucky Revised Statutes, Chapter 40: Veterans | 66 | 2026-01-01 |
| `code/krs-chapter-041/` | Kentucky Revised Statutes, Chapter 41: Department Of The Treasury | 68 | 2026-07-15 |
| `code/krs-chapter-042/` | Kentucky Revised Statutes, Chapter 42: Finance And Administration Cabinet | 184 | 2026-07-15 |
| `code/krs-chapter-043/` | Kentucky Revised Statutes, Chapter 43: Auditor Of Public Accounts | 17 | 2026-07-15 |
| `code/krs-chapter-044/` | Kentucky Revised Statutes, Chapter 44: Claims Upon The Treasury | 39 | 2026-07-15 |
| `code/krs-chapter-045/` | Kentucky Revised Statutes, Chapter 45: Budget And Financial Administration | 161 | 2026-07-15 |
| `code/krs-chapter-045a/` | Kentucky Revised Statutes, Chapter 45A: Kentucky Model Procurement Code | 197 | 2026-07-15 |
| `code/krs-chapter-046/` | Kentucky Revised Statutes, Chapter 46: Report And Accounting Of State Funds By Local Officers | 9 | 2010-07-15 |
| `code/krs-chapter-047/` | Kentucky Revised Statutes, Chapter 47: Appropriations | 16 | 2005-06-20 |
| `code/krs-chapter-048/` | Kentucky Revised Statutes, Chapter 48: Budget | 54 | 2026-07-15 |
| `code/krs-chapter-049/` | Kentucky Revised Statutes, Chapter 49: Office Of Claims And Appeals | 50 | 2024-07-15 |
| `code/krs-chapter-056/` | Kentucky Revised Statutes, Chapter 56: State Lands And Buildings | 166 | 2026-07-15 |
| `code/krs-chapter-057/` | Kentucky Revised Statutes, Chapter 57: Public Printing And Distribution Of Public Documents | 59 | 2026-07-15 |
| `code/krs-chapter-058/` | Kentucky Revised Statutes, Chapter 58: Acquisition And Development Of Public Projects Through Revenue Bonds | 63 | 2021-06-29 |
| `code/krs-chapter-061/` | Kentucky Revised Statutes, Chapter 61: General Provisions As To Offices And Officers -- Social Security For Public Employees -- Employees Retirement System | 278 | 2026-07-15 |
| `code/krs-chapter-062/` | Kentucky Revised Statutes, Chapter 62: Oaths And Bonds | 29 | 2022-07-01 |
| `code/krs-chapter-063/` | Kentucky Revised Statutes, Chapter 63: Resignations, Removals, And Vacancies | 26 | 2024-04-12 |
| `code/krs-chapter-064/` | Kentucky Revised Statutes, Chapter 64: Fees And Compensation Of Public Officers And Employees | 145 | 2026-07-15 |
| `code/krs-chapter-065/` | Kentucky Revised Statutes, Chapter 65: General Provisions Applicable To Counties, Cities, And Other Local Units | 319 | 2026-07-15 |
| `code/krs-chapter-065a/` | Kentucky Revised Statutes, Chapter 65A: Special Purpose Governmental Entities | 11 | 2025-06-27 |
| `code/krs-chapter-066/` | Kentucky Revised Statutes, Chapter 66: Issuance Of Bonds And Control Of Funds | 108 | 2024-07-15 |
| `code/krs-chapter-067/` | Kentucky Revised Statutes, Chapter 67: County Government (Fiscal Courts And County Commissioners) | 173 | 2026-07-15 |
| `code/krs-chapter-067a/` | Kentucky Revised Statutes, Chapter 67A: Urban-County Government | 154 | 2023-06-29 |
| `code/krs-chapter-067b/` | Kentucky Revised Statutes, Chapter 67B: Metropolitan Correctional Services Department | 8 | 2002-07-15 |
| `code/krs-chapter-067c/` | Kentucky Revised Statutes, Chapter 67C: Restructure Of Local Government In County Containing City Of First Class | 57 | 2026-07-15 |
| `code/krs-chapter-068/` | Kentucky Revised Statutes, Chapter 68: County Finance And County Treasurer | 72 | 2026-07-15 |
| `code/krs-chapter-069/` | Kentucky Revised Statutes, Chapter 69: Commonwealth'S And County Attorneys | 66 | 2026-07-15 |
| `code/krs-chapter-070/` | Kentucky Revised Statutes, Chapter 70: Sheriffs, Constables, And County Police Force | 89 | 2026-07-15 |
| `code/krs-chapter-071/` | Kentucky Revised Statutes, Chapter 71: Jailer | 14 | 2020-07-15 |
| `code/krs-chapter-072/` | Kentucky Revised Statutes, Chapter 72: Coroners, Inquests, And Medical Examinations | 62 | 2026-07-15 |
| `code/krs-chapter-073/` | Kentucky Revised Statutes, Chapter 73: Surveyor And Processioners | 26 | 2012-07-12 |
| `code/krs-chapter-074/` | Kentucky Revised Statutes, Chapter 74: Water Districts | 76 | 2021-03-18 |
| `code/krs-chapter-075/` | Kentucky Revised Statutes, Chapter 75: Fire Protection Districts | 41 | 2026-04-10 |
| `code/krs-chapter-075a/` | Kentucky Revised Statutes, Chapter 75A: Consolidated Emergency Services Districts | 14 | 2021-06-29 |
| `code/krs-chapter-076/` | Kentucky Revised Statutes, Chapter 76: City-County Metropolitan Sewer, Sewer Construction, And Sanitation Districts | 132 | 2018-07-14 |
| `code/krs-chapter-077/` | Kentucky Revised Statutes, Chapter 77: Air Pollution Control | 68 | 2025-06-27 |
| `code/krs-chapter-078/` | Kentucky Revised Statutes, Chapter 78: County Police And County Employees Retirement System | 137 | 2026-07-15 |
| `code/krs-chapter-079/` | Kentucky Revised Statutes, Chapter 79: Intercity, Intercounty, And City-County Compacts For Purchasing And Merit Systems -- Retirement And Disability Plans For Employees Of Counties And Cities | 25 | 2019-06-27 |
| `code/krs-chapter-080/` | Kentucky Revised Statutes, Chapter 80: Low-Cost Housing | 132 | 2019-06-27 |
| `code/krs-chapter-081/` | Kentucky Revised Statutes, Chapter 81: City Classification, Boundaries, And Alternative Method Of Consolidating Governmental Services | 62 | 2022-07-14 |
| `code/krs-chapter-081a/` | Kentucky Revised Statutes, Chapter 81A: Annexation | 34 | 2024-07-15 |
| `code/krs-chapter-082/` | Kentucky Revised Statutes, Chapter 82: General Provisions Applicable To Cities | 69 | 2026-07-15 |
| `code/krs-chapter-083/` | Kentucky Revised Statutes, Chapter 83: Organization And Government Of Cities Of The First Class | 72 | 2010-07-15 |
| `code/krs-chapter-083a/` | Kentucky Revised Statutes, Chapter 83A: Organization Of Government In Cities | 30 | 2026-07-15 |
| `code/krs-chapter-090/` | Kentucky Revised Statutes, Chapter 90: City Civil Service | 38 | 2022-07-14 |
| `code/krs-chapter-091/` | Kentucky Revised Statutes, Chapter 91: Finance And Revenue Of Cities Of The First Class | 108 | 2026-07-15 |
| `code/krs-chapter-091a/` | Kentucky Revised Statutes, Chapter 91A: Finance And Revenue Of Cities | 50 | 2026-07-15 |
| `code/krs-chapter-092/` | Kentucky Revised Statutes, Chapter 92: Finance And Revenue Of Cities Other Than The First Class | 95 | 2026-07-15 |
| `code/krs-chapter-094/` | Kentucky Revised Statutes, Chapter 94: Public Works In Cities Other Than The First Class | 128 | 1992-07-14 |
| `code/krs-chapter-095/` | Kentucky Revised Statutes, Chapter 95: City Police And Fire Departments | 197 | 2026-07-15 |
| `code/krs-chapter-095a/` | Kentucky Revised Statutes, Chapter 95A: Fire Protection Personnel | 42 | 2026-07-15 |
| `code/krs-chapter-096/` | Kentucky Revised Statutes, Chapter 96: Utilities In Cities | 161 | 2026-07-15 |
| `code/krs-chapter-096a/` | Kentucky Revised Statutes, Chapter 96A: Mass Transit Authorities | 32 | 2022-07-01 |
| `code/krs-chapter-097/` | Kentucky Revised Statutes, Chapter 97: Parks, Playgrounds, And Recreation | 104 | 2016-07-15 |
| `code/krs-chapter-098/` | Kentucky Revised Statutes, Chapter 98: Health And Welfare In Cities Of The First Class And In Counties Containing Such Cities | 43 | 2007-01-01 |
| `code/krs-chapter-099/` | Kentucky Revised Statutes, Chapter 99: Urban Renewal And Redevelopment | 113 | 2026-07-15 |
| `code/krs-chapter-099a/` | Kentucky Revised Statutes, Chapter 99A: Neighborhood Redevelopment | 10 | 2010-07-15 |
| `code/krs-chapter-100/` | Kentucky Revised Statutes, Chapter 100: Planning And Zoning | 293 | 2026-07-15 |
| `code/krs-chapter-102/` | Kentucky Revised Statutes, Chapter 102: Chambers Of Commerce | 9 | 2015-01-01 |
| `code/krs-chapter-103/` | Kentucky Revised Statutes, Chapter 103: Revenue Bonds For Miscellaneous City Or County Projects | 52 | 2025-03-27 |
| `code/krs-chapter-104/` | Kentucky Revised Statutes, Chapter 104: Flood Control And Water Usage | 76 | 2015-01-01 |
| `code/krs-chapter-106/` | Kentucky Revised Statutes, Chapter 106: Acquisition Of Waterworks By Cities And Water Districts | 27 | 2015-01-01 |
| `code/krs-chapter-107/` | Kentucky Revised Statutes, Chapter 107: Municipal Improvements -- Alternate Methods | 57 | 2019-06-27 |
| `code/krs-chapter-108/` | Kentucky Revised Statutes, Chapter 108: Urban Services Districts -- Ambulance Service Districts | 24 | 2015-01-01 |
| `code/krs-chapter-109/` | Kentucky Revised Statutes, Chapter 109: Local Solid Waste Management | 48 | 2026-04-10 |
| `code/krs-chapter-116/` | Kentucky Revised Statutes, Chapter 116: Voter Registration | 53 | 2026-07-15 |
| `code/krs-chapter-117/` | Kentucky Revised Statutes, Chapter 117: Regulation Of Elections | 225 | 2026-07-15 |
| `code/krs-chapter-117a/` | Kentucky Revised Statutes, Chapter 117A: Uniform Military And Overseas Voters Act | 20 | 2024-04-27 |
| `code/krs-chapter-118/` | Kentucky Revised Statutes, Chapter 118: Conduct Of Elections | 135 | 2026-07-15 |
| `code/krs-chapter-118a/` | Kentucky Revised Statutes, Chapter 118A: Election Of Judges | 23 | 2026-07-15 |
| `code/krs-chapter-118b/` | Kentucky Revised Statutes, Chapter 118B: Districts For United States House Of Representatives | 8 | 2022-01-20 |
| `code/krs-chapter-119/` | Kentucky Revised Statutes, Chapter 119: Election Offenses And Prosecutions | 82 | 2026-04-14 |
| `code/krs-chapter-120/` | Kentucky Revised Statutes, Chapter 120: Election Contests | 44 | 2026-07-15 |
| `code/krs-chapter-121/` | Kentucky Revised Statutes, Chapter 121: Campaign Finance Regulation | 41 | 2026-07-15 |
| `code/krs-chapter-131/` | Kentucky Revised Statutes, Chapter 131: Department Of Revenue | 114 | 2026-07-15 |
| `code/krs-chapter-132/` | Kentucky Revised Statutes, Chapter 132: Levy And Assessment Of Property Taxes | 138 | 2026-07-15 |
| `code/krs-chapter-133/` | Kentucky Revised Statutes, Chapter 133: Supervision, Equalization, And Review Of Assessments | 36 | 2026-07-15 |
| `code/krs-chapter-134/` | Kentucky Revised Statutes, Chapter 134: Payment, Collection, And Refund Of Taxes | 106 | 2026-07-15 |
| `code/krs-chapter-135/` | Kentucky Revised Statutes, Chapter 135: Collection Of Public Claims By Action | 20 | 2010-01-01 |
| `code/krs-chapter-136/` | Kentucky Revised Statutes, Chapter 136: Corporation And Utility Taxes | 132 | 2025-06-27 |
| `code/krs-chapter-137/` | Kentucky Revised Statutes, Chapter 137: License Taxes | 44 | 2024-07-01 |
| `code/krs-chapter-138/` | Kentucky Revised Statutes, Chapter 138: Excise Taxes | 186 | 2026-08-01 |
| `code/krs-chapter-139/` | Kentucky Revised Statutes, Chapter 139: Sales And Use Taxes | 147 | 2026-08-01 |
| `code/krs-chapter-140/` | Kentucky Revised Statutes, Chapter 140: Inheritance And Estate Taxes | 52 | 2026-04-27 |
| `code/krs-chapter-141/` | Kentucky Revised Statutes, Chapter 141: Income Taxes | 194 | 2026-07-15 |
| `code/krs-chapter-142/` | Kentucky Revised Statutes, Chapter 142: Miscellaneous Taxes | 66 | 2026-07-15 |
| `code/krs-chapter-143/` | Kentucky Revised Statutes, Chapter 143: Coal Tax | 19 | 2026-07-15 |
| `code/krs-chapter-143a/` | Kentucky Revised Statutes, Chapter 143A: Natural Resources Severance And Processing Taxes | 21 | 2026-07-15 |
| `code/krs-chapter-144/` | Kentucky Revised Statutes, Chapter 144: Tax Incentives For Economic Development | 9 | 2017-06-29 |
| `code/krs-chapter-146/` | Kentucky Revised Statutes, Chapter 146: Natural Resources | 87 | 2023-06-29 |
| `code/krs-chapter-147/` | Kentucky Revised Statutes, Chapter 147: State And Area Planning -- Regional Development | 76 | 2017-06-29 |
| `code/krs-chapter-147a/` | Kentucky Revised Statutes, Chapter 147A: Program Development | 51 | 2024-07-15 |
| `code/krs-chapter-147b/` | Kentucky Revised Statutes, Chapter 147B: Financial Policy | 8 | 2005-06-20 |
| `code/krs-chapter-148/` | Kentucky Revised Statutes, Chapter 148: Parks And Tourism | 168 | 2026-07-15 |
| `code/krs-chapter-149/` | Kentucky Revised Statutes, Chapter 149: Forestry | 98 | 2025-08-01 |
| `code/krs-chapter-150/` | Kentucky Revised Statutes, Chapter 150: Fish And Wildlife Resources | 152 | 2026-07-15 |
| `code/krs-chapter-151/` | Kentucky Revised Statutes, Chapter 151: Geology And Water Resources | 102 | 2026-04-14 |
| `code/krs-chapter-151b/` | Kentucky Revised Statutes, Chapter 151B: Workforce Education | 105 | 2026-07-15 |
| `code/krs-chapter-152/` | Kentucky Revised Statutes, Chapter 152: Energy Development | 132 | 2018-07-14 |
| `code/krs-chapter-152a/` | Kentucky Revised Statutes, Chapter 152A: Energy | 62 | 1994-07-15 |
| `code/krs-chapter-153/` | Kentucky Revised Statutes, Chapter 153: The Arts -- State Zoo | 50 | 2023-01-01 |
| `code/krs-chapter-154/` | Kentucky Revised Statutes, Chapter 154: Development | 588 | 2026-07-15 |
| `code/krs-chapter-154a/` | Kentucky Revised Statutes, Chapter 154A: State Lottery | 27 | 2025-07-01 |
| `code/krs-chapter-155/` | Kentucky Revised Statutes, Chapter 155: Business Development Corporations | 34 | 2019-06-27 |
| `code/krs-chapter-156/` | Kentucky Revised Statutes, Chapter 156: Department Of Education | 208 | 2026-07-15 |
| `code/krs-chapter-157/` | Kentucky Revised Statutes, Chapter 157: State Support Of Education | 154 | 2026-07-15 |
| `code/krs-chapter-158/` | Kentucky Revised Statutes, Chapter 158: Conduct Of Schools -- Special Programs | 282 | 2026-07-15 |
| `code/krs-chapter-159/` | Kentucky Revised Statutes, Chapter 159: Compulsory Attendance | 32 | 2026-07-15 |
| `code/krs-chapter-160/` | Kentucky Revised Statutes, Chapter 160: School Districts | 189 | 2026-08-01 |
| `code/krs-chapter-161/` | Kentucky Revised Statutes, Chapter 161: School Employees -- Teachers' Retirement And Tenure | 211 | 2026-07-15 |
| `code/krs-chapter-162/` | Kentucky Revised Statutes, Chapter 162: School Property And Buildings | 78 | 2024-07-15 |
| `code/krs-chapter-163/` | Kentucky Revised Statutes, Chapter 163: Vocational Education And Rehabilitation | 58 | 2022-07-01 |
| `code/krs-chapter-164/` | Kentucky Revised Statutes, Chapter 164: State Universities And Colleges -- Council On Postsecondary Education -- Higher Education Assistance | 446 | 2026-07-15 |
| `code/krs-chapter-164a/` | Kentucky Revised Statutes, Chapter 164A: Higher Education Finance | 81 | 2025-03-31 |
| `code/krs-chapter-165/` | Kentucky Revised Statutes, Chapter 165: City Universities And Colleges | 35 | 2015-01-01 |
| `code/krs-chapter-165a/` | Kentucky Revised Statutes, Chapter 165A: Proprietary Education | 31 | 2026-07-15 |
| `code/krs-chapter-167/` | Kentucky Revised Statutes, Chapter 167: Education Of The Physically Handicapped | 30 | 2007-06-26 |
| `code/krs-chapter-168/` | Kentucky Revised Statutes, Chapter 168: Educational Television | 11 | 1998-07-15 |
| `code/krs-chapter-171/` | Kentucky Revised Statutes, Chapter 171: State Libraries -- Librarians -- State Archives And Records -- Historical Affairs | 150 | 2026-07-15 |
| `code/krs-chapter-172/` | Kentucky Revised Statutes, Chapter 172: County Law Libraries | 22 | 2026-07-15 |
| `code/krs-chapter-173/` | Kentucky Revised Statutes, Chapter 173: City, County, And Regional Libraries | 92 | 2026-07-15 |
| `code/krs-chapter-174/` | Kentucky Revised Statutes, Chapter 174: Transportation Cabinet | 46 | 2026-04-16 |
| `code/krs-chapter-175/` | Kentucky Revised Statutes, Chapter 175: Turnpike Authority | 74 | 2009-06-25 |
| `code/krs-chapter-175b/` | Kentucky Revised Statutes, Chapter 175B: Kentucky Public Transportation Infrastructure Authority | 24 | 2017-03-27 |
| `code/krs-chapter-176/` | Kentucky Revised Statutes, Chapter 176: Department Of Highways | 92 | 2026-07-01 |
| `code/krs-chapter-177/` | Kentucky Revised Statutes, Chapter 177: State And Federal Highways -- Limited Access Facilities -- Turnpikes -- Road Bonds -- Billboards | 189 | 2026-07-15 |
| `code/krs-chapter-178/` | Kentucky Revised Statutes, Chapter 178: County Roads -- Grade Crossing Elimination | 56 | 2015-01-01 |
| `code/krs-chapter-179/` | Kentucky Revised Statutes, Chapter 179: County Road Engineer And Maintenance Of Public Roads | 61 | 2026-07-01 |
| `code/krs-chapter-180/` | Kentucky Revised Statutes, Chapter 180: State Bridges, Tunnels, And Ferries | 43 | 1996-07-15 |
| `code/krs-chapter-181/` | Kentucky Revised Statutes, Chapter 181: County And City Bridges, Tunnels, And Ferries | 106 | 2015-01-01 |
| `code/krs-chapter-182/` | Kentucky Revised Statutes, Chapter 182: Waterways And Milldams | 29 | 1980-07-15 |
| `code/krs-chapter-183/` | Kentucky Revised Statutes, Chapter 183: Aviation | 179 | 2026-04-16 |
| `code/krs-chapter-184/` | Kentucky Revised Statutes, Chapter 184: Public Road Districts | 48 | 2022-07-14 |
| `code/krs-chapter-186/` | Kentucky Revised Statutes, Chapter 186: Licensing Of Motor Vehicles, Operators, And Trailers | 253 | 2026-07-15 |
| `code/krs-chapter-186a/` | Kentucky Revised Statutes, Chapter 186A: Automated Motor Vehicle Registration System | 98 | 2026-07-15 |
| `code/krs-chapter-187/` | Kentucky Revised Statutes, Chapter 187: Financial Responsibility Law | 66 | 2017-06-29 |
| `code/krs-chapter-188/` | Kentucky Revised Statutes, Chapter 188: Service Of Process On Nonresident Motorists | 7 | 1988-07-15 |
| `code/krs-chapter-189/` | Kentucky Revised Statutes, Chapter 189: Traffic Regulations -- Vehicle Equipment And Storage | 211 | 2026-07-15 |
| `code/krs-chapter-189a/` | Kentucky Revised Statutes, Chapter 189A: Driving Under The Influence | 45 | 2026-07-15 |
| `code/krs-chapter-190/` | Kentucky Revised Statutes, Chapter 190: Motor Vehicle Sales -- Recyclers | 69 | 2026-07-15 |
| `code/krs-chapter-190a/` | Kentucky Revised Statutes, Chapter 190A: Recreational Vehicle Sales | 14 | 2026-04-14 |
| `code/krs-chapter-194/` | Kentucky Revised Statutes, Chapter 194: Human Resources | 48 | 2020-07-15 |
| `code/krs-chapter-194a/` | Kentucky Revised Statutes, Chapter 194A: Cabinet For Health And Family Services | 114 | 2026-07-15 |
| `code/krs-chapter-195/` | Kentucky Revised Statutes, Chapter 195: Manpower Services | 22 | 2005-06-20 |
| `code/krs-chapter-196/` | Kentucky Revised Statutes, Chapter 196: Corrections | 100 | 2026-07-15 |
| `code/krs-chapter-197/` | Kentucky Revised Statutes, Chapter 197: Penitentiaries | 59 | 2026-07-15 |
| `code/krs-chapter-198a/` | Kentucky Revised Statutes, Chapter 198A: Low-Cost Housing | 48 | 2026-04-14 |
| `code/krs-chapter-198b/` | Kentucky Revised Statutes, Chapter 198B: Housing, Buildings, And Construction -- Building Code | 145 | 2026-07-15 |
| `code/krs-chapter-199/` | Kentucky Revised Statutes, Chapter 199: Protective Services For Children -- Adoption -- Child Care | 183 | 2026-07-15 |
| `code/krs-chapter-200/` | Kentucky Revised Statutes, Chapter 200: Assistance To Children | 89 | 2026-07-15 |
| `code/krs-chapter-201/` | Kentucky Revised Statutes, Chapter 201: Jefferson County Children'S Home | 22 | 1987-07-01 |
| `code/krs-chapter-202a/` | Kentucky Revised Statutes, Chapter 202A: Hospitalization Of Individuals With A Mental Illness | 93 | 2026-10-01 |
| `code/krs-chapter-202b/` | Kentucky Revised Statutes, Chapter 202B: Admission Of An Individual With An Intellectual Disability | 36 | 2013-06-25 |
| `code/krs-chapter-202c/` | Kentucky Revised Statutes, Chapter 202C: Involuntary Commitment Proceedings | 17 | 2026-10-01 |
| `code/krs-chapter-205/` | Kentucky Revised Statutes, Chapter 205: Public Assistance And Medical Assistance | 338 | 2026-07-15 |
| `code/krs-chapter-207/` | Kentucky Revised Statutes, Chapter 207: Aid To The Needy Blind -- Equal Opportunities | 28 | 2024-07-01 |
| `code/krs-chapter-209/` | Kentucky Revised Statutes, Chapter 209: Protection Of Adults | 33 | 2026-04-10 |
| `code/krs-chapter-209a/` | Kentucky Revised Statutes, Chapter 209A: Spousal Abuse Or Neglect | 14 | 2026-07-15 |
| `code/krs-chapter-210/` | Kentucky Revised Statutes, Chapter 210: State And Regional Mental Health Programs | 116 | 2026-07-15 |
| `code/krs-chapter-211/` | Kentucky Revised Statutes, Chapter 211: State Health Programs | 300 | 2026-07-15 |
| `code/krs-chapter-212/` | Kentucky Revised Statutes, Chapter 212: Local Health Programs | 135 | 2024-07-01 |
| `code/krs-chapter-213/` | Kentucky Revised Statutes, Chapter 213: Vital Statistics | 76 | 2025-06-27 |
| `code/krs-chapter-214/` | Kentucky Revised Statutes, Chapter 214: Diseases | 97 | 2025-06-27 |
| `code/krs-chapter-215/` | Kentucky Revised Statutes, Chapter 215: Tuberculosis | 88 | 2005-06-20 |
| `code/krs-chapter-216/` | Kentucky Revised Statutes, Chapter 216: Health Facilities And Services | 237 | 2025-07-01 |
| `code/krs-chapter-216a/` | Kentucky Revised Statutes, Chapter 216A: Licensing Of Nursing Home Administrators | 17 | 2022-07-14 |
| `code/krs-chapter-216b/` | Kentucky Revised Statutes, Chapter 216B: Licensure And Regulation Of Health Facilities And Services | 102 | 2026-07-15 |
| `code/krs-chapter-217/` | Kentucky Revised Statutes, Chapter 217: Foods, Drugs, And Poisons | 273 | 2026-07-15 |
| `code/krs-chapter-217b/` | Kentucky Revised Statutes, Chapter 217B: Fertilizer And Pesticide Use And Application | 60 | 2022-07-14 |
| `code/krs-chapter-217c/` | Kentucky Revised Statutes, Chapter 217C: Milk And Milk Products | 11 | 2019-06-27 |
| `code/krs-chapter-218a/` | Kentucky Revised Statutes, Chapter 218A: Controlled Substances | 129 | 2026-07-15 |
| `code/krs-chapter-218b/` | Kentucky Revised Statutes, Chapter 218B: Medicinal Cannabis | 30 | 2025-01-01 |
| `code/krs-chapter-219/` | Kentucky Revised Statutes, Chapter 219: Hotel, Food Service, And Mobile Home And Recreational Vehicle Park Regulations | 49 | 2024-07-15 |
| `code/krs-chapter-220/` | Kentucky Revised Statutes, Chapter 220: Sanitation Districts | 108 | 2018-07-14 |
| `code/krs-chapter-221/` | Kentucky Revised Statutes, Chapter 221: Frozen Food Locker Plants | 12 | 2019-07-01 |
| `code/krs-chapter-222/` | Kentucky Revised Statutes, Chapter 222: Kentucky Alcohol And Substance Use Disorder Prevention, Intervention, And Treatment Law | 88 | 2026-04-10 |
| `code/krs-chapter-223/` | Kentucky Revised Statutes, Chapter 223: Sanitarians, Water Plant Operators, And Water Well Construction Practices | 32 | 2024-07-15 |
| `code/krs-chapter-224/` | Kentucky Revised Statutes, Chapter 224: Environmental Protection | 626 | 2026-07-15 |
| `code/krs-chapter-224a/` | Kentucky Revised Statutes, Chapter 224A: Kentucky Infrastructure Authority | 62 | 2026-04-14 |
| `code/krs-chapter-226/` | Kentucky Revised Statutes, Chapter 226: Pawnbrokers | 11 | 2018-07-14 |
| `code/krs-chapter-227/` | Kentucky Revised Statutes, Chapter 227: Fire Prevention And Protection -- Electricians | 112 | 2026-07-15 |
| `code/krs-chapter-227a/` | Kentucky Revised Statutes, Chapter 227A: Electricians And Electrical Contractors | 15 | 2024-07-15 |
| `code/krs-chapter-229/` | Kentucky Revised Statutes, Chapter 229: Boxing And Wrestling | 52 | 2025-06-27 |
| `code/krs-chapter-230/` | Kentucky Revised Statutes, Chapter 230: Kentucky Horse Racing And Gaming Corporation | 156 | 2026-07-15 |
| `code/krs-chapter-231/` | Kentucky Revised Statutes, Chapter 231: Places Of Entertainment | 18 | 1988-07-15 |
| `code/krs-chapter-232/` | Kentucky Revised Statutes, Chapter 232: Nudist Societies | 10 | 1978-06-17 |
| `code/krs-chapter-233/` | Kentucky Revised Statutes, Chapter 233: Abatement Of Houses Of Prostitution | 16 | 1992-07-01 |
| `code/krs-chapter-234/` | Kentucky Revised Statutes, Chapter 234: Liquefied Petroleum Gas And Other Flammable Liquids | 59 | 2021-06-29 |
| `code/krs-chapter-235/` | Kentucky Revised Statutes, Chapter 235: Boats And Boating | 55 | 2026-07-15 |
| `code/krs-chapter-236/` | Kentucky Revised Statutes, Chapter 236: Boiler And Pressure Vessel Safety | 25 | 2018-07-14 |
| `code/krs-chapter-237/` | Kentucky Revised Statutes, Chapter 237: Firearms And Destructive Devices | 41 | 2026-07-15 |
| `code/krs-chapter-238/` | Kentucky Revised Statutes, Chapter 238: Charitable Gaming | 63 | 2026-07-15 |
| `code/krs-chapter-241/` | Kentucky Revised Statutes, Chapter 241: Alcoholic Beverages -- Administration And Control | 33 | 2025-07-01 |
| `code/krs-chapter-242/` | Kentucky Revised Statutes, Chapter 242: Alcoholic Beverages -- Local Option | 70 | 2024-07-15 |
| `code/krs-chapter-243/` | Kentucky Revised Statutes, Chapter 243: Alcoholic Beverages -- Licenses And Taxes | 160 | 2026-07-15 |
| `code/krs-chapter-244/` | Kentucky Revised Statutes, Chapter 244: Alcoholic Beverages -- Prohibitions, Restrictions, And Regulations | 84 | 2025-06-27 |
| `code/krs-chapter-246/` | Kentucky Revised Statutes, Chapter 246: Department Of Agriculture | 71 | 2026-07-15 |
| `code/krs-chapter-247/` | Kentucky Revised Statutes, Chapter 247: Promotion Of Agriculture And Horticulture | 330 | 2026-07-15 |
| `code/krs-chapter-248/` | Kentucky Revised Statutes, Chapter 248: Tobacco | 99 | 2026-07-15 |
| `code/krs-chapter-249/` | Kentucky Revised Statutes, Chapter 249: Trees, Plants, Weeds, And Pests | 79 | 2022-07-14 |
| `code/krs-chapter-250/` | Kentucky Revised Statutes, Chapter 250: Agricultural Seeds, Feeding Stuffs, And Fertilizers | 143 | 2020-02-10 |
| `code/krs-chapter-251/` | Kentucky Revised Statutes, Chapter 251: Grain Warehouses | 80 | 2026-07-15 |
| `code/krs-chapter-252/` | Kentucky Revised Statutes, Chapter 252: Apiaries | 27 | 2008-07-15 |
| `code/krs-chapter-253/` | Kentucky Revised Statutes, Chapter 253: Marks And Brands Of Livestock | 14 | 2017-06-29 |
| `code/krs-chapter-256/` | Kentucky Revised Statutes, Chapter 256: Fences | 20 | 2017-06-29 |
| `code/krs-chapter-257/` | Kentucky Revised Statutes, Chapter 257: Livestock And Poultry Disease Control | 70 | 2026-07-15 |
| `code/krs-chapter-258/` | Kentucky Revised Statutes, Chapter 258: Animal Control And Protection | 96 | 2026-07-15 |
| `code/krs-chapter-259/` | Kentucky Revised Statutes, Chapter 259: Strays And Animals Running At Large | 23 | 2026-07-15 |
| `code/krs-chapter-260/` | Kentucky Revised Statutes, Chapter 260: Marketing Of Agricultural Products | 166 | 2026-07-15 |
| `code/krs-chapter-261/` | Kentucky Revised Statutes, Chapter 261: Stockyards | 33 | 2017-06-29 |
| `code/krs-chapter-262/` | Kentucky Revised Statutes, Chapter 262: Soil And Water Conservation | 120 | 2026-04-13 |
| `code/krs-chapter-266/` | Kentucky Revised Statutes, Chapter 266: Levees | 23 | 2013-03-21 |
| `code/krs-chapter-267/` | Kentucky Revised Statutes, Chapter 267: Drainage And Reclamation Act Of 1912 | 60 | 2019-06-27 |
| `code/krs-chapter-268/` | Kentucky Revised Statutes, Chapter 268: Drainage And Reclamation Act Of 1918 | 68 | 2013-03-21 |
| `code/krs-chapter-269/` | Kentucky Revised Statutes, Chapter 269: Miscellaneous Provisions As To Ditches, Drainage, And Reclamation | 28 | 2013-03-21 |
| `code/krs-chapter-271b/` | Kentucky Revised Statutes, Chapter 271B: Business Corporations | 197 | 2017-06-29 |
| `code/krs-chapter-272/` | Kentucky Revised Statutes, Chapter 272: Cooperative Corporations And Associations | 90 | 2019-06-27 |
| `code/krs-chapter-272a/` | Kentucky Revised Statutes, Chapter 272A: Kentucky Uniform Limited Cooperative Association Act | 123 | 2017-06-29 |
| `code/krs-chapter-273/` | Kentucky Revised Statutes, Chapter 273: Religious, Charitable, And Educational Societies -- Nonstock, Nonprofit Corporations | 200 | 2026-04-10 |
| `code/krs-chapter-273a/` | Kentucky Revised Statutes, Chapter 273A: Kentucky Uniform Unincorporated Nonprofit Association Act | 33 | 2017-06-29 |
| `code/krs-chapter-274/` | Kentucky Revised Statutes, Chapter 274: Professional Service Corporations | 47 | 2011-06-08 |
| `code/krs-chapter-275/` | Kentucky Revised Statutes, Chapter 275: Limited Liability Companies | 110 | 2026-10-29 |
| `code/krs-chapter-276/` | Kentucky Revised Statutes, Chapter 276: Railroad Commission -- Rates And Service Of Common Carriers | 55 | 2010-07-15 |
| `code/krs-chapter-277/` | Kentucky Revised Statutes, Chapter 277: Railroads -- Organization And Operating Regulations | 47 | 2026-07-15 |
| `code/krs-chapter-278/` | Kentucky Revised Statutes, Chapter 278: Public Service Commission | 175 | 2026-07-15 |
| `code/krs-chapter-279/` | Kentucky Revised Statutes, Chapter 279: Rural Electric And Rural Telephone Cooperative Corporations | 55 | 2011-01-01 |
| `code/krs-chapter-280/` | Kentucky Revised Statutes, Chapter 280: Private Toll Bridges And Ferries | 34 | 2000-12-01 |
| `code/krs-chapter-281/` | Kentucky Revised Statutes, Chapter 281: Motor Carriers | 204 | 2026-08-01 |
| `code/krs-chapter-281a/` | Kentucky Revised Statutes, Chapter 281A: Commercial Driver'S Licenses | 39 | 2026-04-13 |
| `code/krs-chapter-286/` | Kentucky Revised Statutes, Chapter 286: Kentucky Financial Services Code | 520 | 2026-07-15 |
| `code/krs-chapter-292/` | Kentucky Revised Statutes, Chapter 292: Securities (Blue Sky Law) | 94 | 2025-06-27 |
| `code/krs-chapter-299/` | Kentucky Revised Statutes, Chapter 299: Assessment Or Cooperative Insurance | 68 | 2026-07-15 |
| `code/krs-chapter-303/` | Kentucky Revised Statutes, Chapter 303: Burial Associations | 39 | 2010-07-15 |
| `code/krs-chapter-304/` | Kentucky Revised Statutes, Chapter 304: Insurance Code | 2567 | 2026-07-15 |
| `code/krs-chapter-306/` | Kentucky Revised Statutes, Chapter 306: Hotels | 4 | 1942-10-01 |
| `code/krs-chapter-307/` | Kentucky Revised Statutes, Chapter 307: Cemeteries | 22 | 2002-07-15 |
| `code/krs-chapter-309/` | Kentucky Revised Statutes, Chapter 309: Miscellaneous Occupations And Professions | 101 | 2026-07-15 |
| `code/krs-chapter-310/` | Kentucky Revised Statutes, Chapter 310: Dietitians And Nutritionists | 17 | 2026-07-15 |
| `code/krs-chapter-311/` | Kentucky Revised Statutes, Chapter 311: Physicians, Osteopaths, Podiatrists, And Related Medical Practitioners | 394 | 2026-07-15 |
| `code/krs-chapter-311a/` | Kentucky Revised Statutes, Chapter 311A: Emergency Medical Services | 47 | 2026-07-15 |
| `code/krs-chapter-311b/` | Kentucky Revised Statutes, Chapter 311B: Medical Imaging, Radiation Therapy, And Related Occupations | 19 | 2025-06-27 |
| `code/krs-chapter-312/` | Kentucky Revised Statutes, Chapter 312: Chiropractors | 48 | 2019-06-27 |
| `code/krs-chapter-313/` | Kentucky Revised Statutes, Chapter 313: Dentists And Dental Specialists | 75 | 2026-04-13 |
| `code/krs-chapter-314/` | Kentucky Revised Statutes, Chapter 314: Registered Nurses -- Practical Nurses | 109 | 2026-07-15 |
| `code/krs-chapter-314a/` | Kentucky Revised Statutes, Chapter 314A: Respiratory Care Practitioners | 15 | 2026-07-15 |
| `code/krs-chapter-315/` | Kentucky Revised Statutes, Chapter 315: Pharmacists And Pharmacies | 94 | 2025-06-27 |
| `code/krs-chapter-316/` | Kentucky Revised Statutes, Chapter 316: Embalmers And Funeral Directors | 42 | 2021-06-29 |
| `code/krs-chapter-317/` | Kentucky Revised Statutes, Chapter 317: Barbers | 58 | 2025-06-27 |
| `code/krs-chapter-317a/` | Kentucky Revised Statutes, Chapter 317A: Cosmetologists | 22 | 2025-06-27 |
| `code/krs-chapter-318/` | Kentucky Revised Statutes, Chapter 318: Plumbers And Plumbing | 36 | 2018-07-14 |
| `code/krs-chapter-319/` | Kentucky Revised Statutes, Chapter 319: Psychologists | 37 | 2026-07-15 |
| `code/krs-chapter-319a/` | Kentucky Revised Statutes, Chapter 319A: Occupational Therapists | 25 | 2026-07-15 |
| `code/krs-chapter-319b/` | Kentucky Revised Statutes, Chapter 319B: Prosthetists, Orthotists, And Pedorthists | 15 | 2019-06-27 |
| `code/krs-chapter-319c/` | Kentucky Revised Statutes, Chapter 319C: Applied Behavior Analysts | 15 | 2026-07-15 |
| `code/krs-chapter-320/` | Kentucky Revised Statutes, Chapter 320: Optometrists | 49 | 2019-06-27 |
| `code/krs-chapter-321/` | Kentucky Revised Statutes, Chapter 321: Veterinarians | 75 | 2025-06-27 |
| `code/krs-chapter-322/` | Kentucky Revised Statutes, Chapter 322: Professional Engineers And Land Surveyors | 56 | 2026-07-15 |
| `code/krs-chapter-322a/` | Kentucky Revised Statutes, Chapter 322A: Professional Geologists | 12 | 2012-07-12 |
| `code/krs-chapter-323/` | Kentucky Revised Statutes, Chapter 323: Architects | 41 | 2021-06-29 |
| `code/krs-chapter-323a/` | Kentucky Revised Statutes, Chapter 323A: Landscape Architecture | 26 | 2017-06-29 |
| `code/krs-chapter-324/` | Kentucky Revised Statutes, Chapter 324: Real Estate Brokers And Sales Associates | 77 | 2026-07-15 |
| `code/krs-chapter-324a/` | Kentucky Revised Statutes, Chapter 324A: Real Property Appraisers | 30 | 2026-07-15 |
| `code/krs-chapter-324b/` | Kentucky Revised Statutes, Chapter 324B: Department Of Professional Licensing -- Kentucky Real Estate Authority | 7 | 2026-07-15 |
| `code/krs-chapter-325/` | Kentucky Revised Statutes, Chapter 325: Public Accountants | 56 | 2026-07-15 |
| `code/krs-chapter-326/` | Kentucky Revised Statutes, Chapter 326: Ophthalmic Dispensers | 14 | 2024-07-15 |
| `code/krs-chapter-327/` | Kentucky Revised Statutes, Chapter 327: Physical Therapists | 20 | 2026-07-15 |
| `code/krs-chapter-329/` | Kentucky Revised Statutes, Chapter 329: Detection Of Deception Examiners | 20 | 2017-06-29 |
| `code/krs-chapter-329a/` | Kentucky Revised Statutes, Chapter 329A: Private Investigators | 18 | 2017-06-29 |
| `code/krs-chapter-330/` | Kentucky Revised Statutes, Chapter 330: Auctioneers And Auction House Operators | 31 | 2025-06-27 |
| `code/krs-chapter-332/` | Kentucky Revised Statutes, Chapter 332: Driver Training Schools And Instructors | 24 | 2012-07-12 |
| `code/krs-chapter-333/` | Kentucky Revised Statutes, Chapter 333: Medical Laboratories | 28 | 2022-04-12 |
| `code/krs-chapter-334/` | Kentucky Revised Statutes, Chapter 334: Specialists In Hearing Instruments | 23 | 2023-06-29 |
| `code/krs-chapter-334a/` | Kentucky Revised Statutes, Chapter 334A: Speech-Language Pathologists And Audiologists | 36 | 2026-07-15 |
| `code/krs-chapter-335/` | Kentucky Revised Statutes, Chapter 335: Social Workers And Professional Counselors | 69 | 2026-07-15 |
| `code/krs-chapter-335b/` | Kentucky Revised Statutes, Chapter 335B: Licensing And Public Employment Qualifications | 14 | 2026-07-15 |
| `code/krs-chapter-336/` | Kentucky Revised Statutes, Chapter 336: Labor And Employment | 75 | 2023-06-29 |
| `code/krs-chapter-337/` | Kentucky Revised Statutes, Chapter 337: Wages And Hours | 70 | 2026-04-10 |
| `code/krs-chapter-338/` | Kentucky Revised Statutes, Chapter 338: Occupational Safety And Health Of Employees | 48 | 2025-06-27 |
| `code/krs-chapter-339/` | Kentucky Revised Statutes, Chapter 339: Child Labor | 51 | 2024-07-15 |
| `code/krs-chapter-341/` | Kentucky Revised Statutes, Chapter 341: Unemployment Compensation | 145 | 2026-07-15 |
| `code/krs-chapter-342/` | Kentucky Revised Statutes, Chapter 342: Workers' Compensation | 239 | 2026-07-15 |
| `code/krs-chapter-343/` | Kentucky Revised Statutes, Chapter 343: Apprenticeship | 9 | 2022-07-01 |
| `code/krs-chapter-344/` | Kentucky Revised Statutes, Chapter 344: Civil Rights | 79 | 2023-06-29 |
| `code/krs-chapter-345/` | Kentucky Revised Statutes, Chapter 345: Collective Bargaining For Firefighters | 13 | 2022-07-01 |
| `code/krs-chapter-347/` | Kentucky Revised Statutes, Chapter 347: Persons With Developmental Disabilities | 6 | 2022-07-01 |
| `code/krs-chapter-349/` | Kentucky Revised Statutes, Chapter 349: Coalbed Methane Development | 32 | 2017-06-29 |
| `code/krs-chapter-350/` | Kentucky Revised Statutes, Chapter 350: Surface Coal Mining | 139 | 2026-07-15 |
| `code/krs-chapter-351/` | Kentucky Revised Statutes, Chapter 351: Department For Natural Resources | 83 | 2025-06-27 |
| `code/krs-chapter-352/` | Kentucky Revised Statutes, Chapter 352: Mining Regulations | 81 | 2020-07-15 |
| `code/krs-chapter-353/` | Kentucky Revised Statutes, Chapter 353: Mineral Conservation And Development | 160 | 2026-07-15 |
| `code/krs-chapter-355/` | Kentucky Revised Statutes, Chapter 355: Uniform Commercial Code | 702 | 2025-01-01 |
| `code/krs-chapter-359/` | Kentucky Revised Statutes, Chapter 359: Self-Service Storage Facilities | 25 | 2021-06-29 |
| `code/krs-chapter-360/` | Kentucky Revised Statutes, Chapter 360: Interest And Usury | 28 | 2018-07-14 |
| `code/krs-chapter-362/` | Kentucky Revised Statutes, Chapter 362: Partnerships | 392 | 2017-06-29 |
| `code/krs-chapter-363/` | Kentucky Revised Statutes, Chapter 363: Weights, Measures, And Millers' Tolls | 86 | 2026-07-15 |
| `code/krs-chapter-364/` | Kentucky Revised Statutes, Chapter 364: Drifts, Logs, And Timber | 14 | 2017-06-29 |
| `code/krs-chapter-365/` | Kentucky Revised Statutes, Chapter 365: Trade Practices | 171 | 2025-01-01 |
| `code/krs-chapter-366/` | Kentucky Revised Statutes, Chapter 366: Sale Of Checks Law | 17 | 2006-10-01 |
| `code/krs-chapter-367/` | Kentucky Revised Statutes, Chapter 367: Consumer Protection | 315 | 2026-07-15 |
| `code/krs-chapter-369/` | Kentucky Revised Statutes, Chapter 369: Information Technology | 27 | 2026-07-15 |
| `code/krs-chapter-371/` | Kentucky Revised Statutes, Chapter 371: Formality And Assignability Of Contracts -- Installment Sales Contracts | 45 | 2025-06-27 |
| `code/krs-chapter-372/` | Kentucky Revised Statutes, Chapter 372: Contracts Against Public Policy | 17 | 2018-07-14 |
| `code/krs-chapter-376/` | Kentucky Revised Statutes, Chapter 376: Statutory Liens | 63 | 2024-07-15 |
| `code/krs-chapter-378a/` | Kentucky Revised Statutes, Chapter 378A: Kentucky Uniform Voidable Transactions Act | 15 | 2016-01-01 |
| `code/krs-chapter-379/` | Kentucky Revised Statutes, Chapter 379: Voluntary Assignments | 17 | 1982-07-01 |
| `code/krs-chapter-380/` | Kentucky Revised Statutes, Chapter 380: Debt Adjusting | 14 | 2024-04-05 |
| `code/krs-chapter-381/` | Kentucky Revised Statutes, Chapter 381: Title To Property And Restrictions On Use, Ownership, And Alienation | 207 | 2026-10-29 |
| `code/krs-chapter-382/` | Kentucky Revised Statutes, Chapter 382: Conveyances And Encumbrances | 99 | 2026-10-29 |
| `code/krs-chapter-383/` | Kentucky Revised Statutes, Chapter 383: Rental Of Property -- Forcible Entry And Detainer -- Uniform Residential Landlord And Tenant Act | 96 | 2025-06-27 |
| `code/krs-chapter-384/` | Kentucky Revised Statutes, Chapter 384: Control Of Property And Exercise Of Rights Of Persons In Armed Forces -- Contracts Of Infant War Veterans | 9 | 1982-07-01 |
| `code/krs-chapter-385/` | Kentucky Revised Statutes, Chapter 385: Uniform Transfers To Minors Act | 55 | 1986-07-15 |
| `code/krs-chapter-386/` | Kentucky Revised Statutes, Chapter 386: Administration Of Trusts -- Legal Investments -- Uniform Principal And Income Act | 177 | 2026-07-15 |
| `code/krs-chapter-386a/` | Kentucky Revised Statutes, Chapter 386A: Kentucky Uniform Statutory Trust Act (2012) | 76 | 2017-06-29 |
| `code/krs-chapter-386b/` | Kentucky Revised Statutes, Chapter 386B: Uniform Trust Code | 140 | 2026-07-15 |
| `code/krs-chapter-387/` | Kentucky Revised Statutes, Chapter 387: Guardians -- Conservators -- Curators Of Convicts | 121 | 2026-10-01 |
| `code/krs-chapter-388/` | Kentucky Revised Statutes, Chapter 388: Uniform Veterans' Guardianship Act | 39 | 2017-06-29 |
| `code/krs-chapter-389a/` | Kentucky Revised Statutes, Chapter 389A: Fiducial And Judicial Sales Of Real Estate | 9 | 2023-06-29 |
| `code/krs-chapter-390/` | Kentucky Revised Statutes, Chapter 390: Uniform Powers Of Appointment Act | 37 | 2020-07-15 |
| `code/krs-chapter-391/` | Kentucky Revised Statutes, Chapter 391: Descent And Distribution | 44 | 2026-07-15 |
| `code/krs-chapter-392/` | Kentucky Revised Statutes, Chapter 392: Dower And Curtesy | 14 | 2026-07-15 |
| `code/krs-chapter-393/` | Kentucky Revised Statutes, Chapter 393: Escheats | 46 | 2022-07-01 |
| `code/krs-chapter-393a/` | Kentucky Revised Statutes, Chapter 393A: Revised Uniform Unclaimed Property Act | 87 | 2026-07-15 |
| `code/krs-chapter-394/` | Kentucky Revised Statutes, Chapter 394: Wills | 98 | 2026-07-15 |
| `code/krs-chapter-395/` | Kentucky Revised Statutes, Chapter 395: Personal Representatives | 94 | 2026-07-15 |
| `code/krs-chapter-395a/` | Kentucky Revised Statutes, Chapter 395A: Revised Uniform Fiduciary Access To Digital Assets Act (2015) | 18 | 2021-06-29 |
| `code/krs-chapter-396/` | Kentucky Revised Statutes, Chapter 396: Claims Against Decedents' Estates | 43 | 2021-06-29 |
| `code/krs-chapter-397/` | Kentucky Revised Statutes, Chapter 397: Uniform Simultaneous Death Act | 17 | 1998-07-15 |
| `code/krs-chapter-401/` | Kentucky Revised Statutes, Chapter 401: Change Of Name | 4 | 2026-07-15 |
| `code/krs-chapter-402/` | Kentucky Revised Statutes, Chapter 402: Marriage | 37 | 2025-06-27 |
| `code/krs-chapter-403/` | Kentucky Revised Statutes, Chapter 403: Dissolution Of Marriage -- Child Custody | 181 | 2026-07-15 |
| `code/krs-chapter-403a/` | Kentucky Revised Statutes, Chapter 403A: Uniform Deployed Parents Custody And Visitation Act | 30 | 2021-06-29 |
| `code/krs-chapter-404/` | Kentucky Revised Statutes, Chapter 404: Contracts And Separate Estate Of Married Women | 6 | 1984-07-13 |
| `code/krs-chapter-405/` | Kentucky Revised Statutes, Chapter 405: Parent And Child | 69 | 2025-07-01 |
| `code/krs-chapter-406/` | Kentucky Revised Statutes, Chapter 406: Uniform Act On Paternity | 38 | 2025-07-01 |
| `code/krs-chapter-407/` | Kentucky Revised Statutes, Chapter 407: Interstate Support Enforcement | 126 | 2025-07-01 |
| `code/krs-chapter-411/` | Kentucky Revised Statutes, Chapter 411: Rights Of Action And Survival Of Actions | 105 | 2026-07-15 |
| `code/krs-chapter-412/` | Kentucky Revised Statutes, Chapter 412: Suretyship, Joint Obligations, And Contribution | 16 | 1982-07-15 |
| `code/krs-chapter-413/` | Kentucky Revised Statutes, Chapter 413: Limitation Of Actions | 51 | 2026-07-15 |
| `code/krs-chapter-415/` | Kentucky Revised Statutes, Chapter 415: Repeal Or Vacation Of Charters -- Usurpation | 8 | 1953-07-01 |
| `code/krs-chapter-416/` | Kentucky Revised Statutes, Chapter 416: Eminent Domain | 68 | 2026-04-13 |
| `code/krs-chapter-417/` | Kentucky Revised Statutes, Chapter 417: Arbitration And Award | 34 | 2019-06-27 |
| `code/krs-chapter-418/` | Kentucky Revised Statutes, Chapter 418: Summary Proceedings -- Declaratory Judgments | 17 | 2003-06-24 |
| `code/krs-chapter-421/` | Kentucky Revised Statutes, Chapter 421: Witnesses | 57 | 2020-11-03 |
| `code/krs-chapter-422/` | Kentucky Revised Statutes, Chapter 422: Evidence And Lost Records | 56 | 2024-07-15 |
| `code/krs-chapter-423/` | Kentucky Revised Statutes, Chapter 423: Notaries Public And Commissioners Of Foreign Deeds | 53 | 2023-06-29 |
| `code/krs-chapter-424/` | Kentucky Revised Statutes, Chapter 424: Legal Notices | 37 | 2026-07-15 |
| `code/krs-chapter-425/` | Kentucky Revised Statutes, Chapter 425: Provisional Remedies | 151 | 2026-07-15 |
| `code/krs-chapter-426/` | Kentucky Revised Statutes, Chapter 426: Enforcement Of Judgments | 113 | 2026-07-15 |
| `code/krs-chapter-427/` | Kentucky Revised Statutes, Chapter 427: Exemptions | 23 | 2017-06-29 |
| `code/krs-chapter-431/` | Kentucky Revised Statutes, Chapter 431: General Provisions Concerning Crimes And Punishments | 98 | 2026-07-15 |
| `code/krs-chapter-432/` | Kentucky Revised Statutes, Chapter 432: Offenses Against The State And Public Justice | 65 | 2000-07-14 |
| `code/krs-chapter-433/` | Kentucky Revised Statutes, Chapter 433: Offenses Against Property By Force | 127 | 2026-04-14 |
| `code/krs-chapter-434/` | Kentucky Revised Statutes, Chapter 434: Offenses Against Property By Fraud | 97 | 2025-06-27 |
| `code/krs-chapter-436/` | Kentucky Revised Statutes, Chapter 436: Offenses Against Morality | 82 | 2026-07-15 |
| `code/krs-chapter-437/` | Kentucky Revised Statutes, Chapter 437: Offenses Against Public Peace -- Conspiracies | 28 | 1990-07-13 |
| `code/krs-chapter-438/` | Kentucky Revised Statutes, Chapter 438: Offenses Against Public Health And Safety | 69 | 2026-04-10 |
| `code/krs-chapter-439/` | Kentucky Revised Statutes, Chapter 439: Probation And Parole | 131 | 2026-07-15 |
| `code/krs-chapter-440/` | Kentucky Revised Statutes, Chapter 440: Escapes, Fugitives From Justice, And Extradition | 51 | 2000-07-14 |
| `code/krs-chapter-441/` | Kentucky Revised Statutes, Chapter 441: Jails And County Prisoners | 120 | 2026-04-14 |
| `code/krs-chapter-446/` | Kentucky Revised Statutes, Chapter 446: Construction Of Statutes | 39 | 2025-06-27 |
| `code/krs-chapter-447/` | Kentucky Revised Statutes, Chapter 447: Public Laws In Force -- Court Rules | 28 | 1976-06-19 |
| `code/krs-chapter-451/` | Kentucky Revised Statutes, Chapter 451: Practice In Circuit Courts | 23 | 1978-01-02 |
| `code/krs-chapter-452/` | Kentucky Revised Statutes, Chapter 452: Venue And Change Of Venue | 70 | 2024-04-12 |
| `code/krs-chapter-453/` | Kentucky Revised Statutes, Chapter 453: Costs | 31 | 2017-06-29 |
| `code/krs-chapter-454/` | Kentucky Revised Statutes, Chapter 454: Miscellaneous Civil Practice Provisions | 57 | 2024-07-15 |
| `code/krs-chapter-455/` | Kentucky Revised Statutes, Chapter 455: Miscellaneous Criminal Practice Provisions | 20 | 2021-06-29 |
| `code/krs-chapter-456/` | Kentucky Revised Statutes, Chapter 456: Civil Orders Of Protection | 19 | 2026-07-15 |
| `code/krs-chapter-457/` | Kentucky Revised Statutes, Chapter 457: Uniform Power Of Attorney Act (2006) | 49 | 2026-07-15 |
| `code/krs-chapter-500/` | Kentucky Revised Statutes, Chapter 500: General Provisions | 16 | 2026-10-29 |
| `code/krs-chapter-501/` | Kentucky Revised Statutes, Chapter 501: General Principles Of Liability | 11 | 2026-10-29 |
| `code/krs-chapter-502/` | Kentucky Revised Statutes, Chapter 502: Parties To Offenses: Accountability | 6 | 2026-10-29 |
| `code/krs-chapter-503/` | Kentucky Revised Statutes, Chapter 503: General Principles Of Justification | 14 | 2026-10-29 |
| `code/krs-chapter-504/` | Kentucky Revised Statutes, Chapter 504: Responsibility | 16 | 2026-10-29 |
| `code/krs-chapter-505/` | Kentucky Revised Statutes, Chapter 505: Protection Against Unfair Or Oppressive Prosecution | 6 | 2026-10-29 |
| `code/krs-chapter-506/` | Kentucky Revised Statutes, Chapter 506: Inchoate Offenses | 20 | 2026-10-29 |
| `code/krs-chapter-507/` | Kentucky Revised Statutes, Chapter 507: Criminal Homicide | 7 | 2026-10-29 |
| `code/krs-chapter-507a/` | Kentucky Revised Statutes, Chapter 507A: Fetal Homicide | 6 | 2004-02-20 |
| `code/krs-chapter-508/` | Kentucky Revised Statutes, Chapter 508: Assault And Related Offenses | 30 | 2026-10-29 |
| `code/krs-chapter-509/` | Kentucky Revised Statutes, Chapter 509: Kidnapping And Related Offenses | 8 | 2026-10-29 |
| `code/krs-chapter-510/` | Kentucky Revised Statutes, Chapter 510: Sexual Offenses | 25 | 2026-10-29 |
| `code/krs-chapter-511/` | Kentucky Revised Statutes, Chapter 511: Burglary And Related Offenses | 12 | 2026-10-29 |
| `code/krs-chapter-512/` | Kentucky Revised Statutes, Chapter 512: Criminal Damage To Property | 9 | 2026-10-29 |
| `code/krs-chapter-513/` | Kentucky Revised Statutes, Chapter 513: Arson And Related Offenses | 5 | 2026-10-29 |
| `code/krs-chapter-514/` | Kentucky Revised Statutes, Chapter 514: Theft And Related Offenses | 18 | 2026-10-29 |
| `code/krs-chapter-515/` | Kentucky Revised Statutes, Chapter 515: Robbery | 4 | 2026-10-29 |
| `code/krs-chapter-516/` | Kentucky Revised Statutes, Chapter 516: Forgery And Related Offenses | 14 | 2026-10-29 |
| `code/krs-chapter-517/` | Kentucky Revised Statutes, Chapter 517: Business And Commercial Frauds | 13 | 2026-10-29 |
| `code/krs-chapter-518/` | Kentucky Revised Statutes, Chapter 518: Miscellaneous Crimes Affecting Businesses, Occupations, And Professions | 9 | 2026-10-29 |
| `code/krs-chapter-519/` | Kentucky Revised Statutes, Chapter 519: Obstruction Of Public Administration | 12 | 2026-10-29 |
| `code/krs-chapter-520/` | Kentucky Revised Statutes, Chapter 520: Escape And Other Offenses Relating To Custody | 16 | 2026-10-29 |
| `code/krs-chapter-521/` | Kentucky Revised Statutes, Chapter 521: Bribery And Corrupt Influences | 6 | 2026-10-29 |
| `code/krs-chapter-522/` | Kentucky Revised Statutes, Chapter 522: Abuse Of Public Office | 5 | 2026-10-29 |
| `code/krs-chapter-523/` | Kentucky Revised Statutes, Chapter 523: Perjury And Related Offenses | 11 | 2026-10-29 |
| `code/krs-chapter-524/` | Kentucky Revised Statutes, Chapter 524: Interference With Judicial Administration | 16 | 2026-10-29 |
| `code/krs-chapter-525/` | Kentucky Revised Statutes, Chapter 525: Riot, Disorderly Conduct, And Related Offenses | 33 | 2026-10-29 |
| `code/krs-chapter-526/` | Kentucky Revised Statutes, Chapter 526: Eavesdropping And Related Offenses | 8 | 2026-10-29 |
| `code/krs-chapter-527/` | Kentucky Revised Statutes, Chapter 527: Offenses Relating To Firearms And Weapons | 14 | 2026-10-29 |
| `code/krs-chapter-528/` | Kentucky Revised Statutes, Chapter 528: Gambling | 15 | 2026-10-29 |
| `code/krs-chapter-529/` | Kentucky Revised Statutes, Chapter 529: Prostitution Offenses | 18 | 2026-10-29 |
| `code/krs-chapter-530/` | Kentucky Revised Statutes, Chapter 530: Family Offenses | 10 | 2026-10-29 |
| `code/krs-chapter-531/` | Kentucky Revised Statutes, Chapter 531: Pornography | 29 | 2026-10-29 |
| `code/krs-chapter-532/` | Kentucky Revised Statutes, Chapter 532: Classification And Designation Of Offenses -- Authorized Disposition | 55 | 2026-10-29 |
| `code/krs-chapter-533/` | Kentucky Revised Statutes, Chapter 533: Probation And Conditional Discharge | 33 | 2026-10-29 |
| `code/krs-chapter-534/` | Kentucky Revised Statutes, Chapter 534: Fines | 8 | 2026-10-29 |
| `code/krs-chapter-600/` | Kentucky Revised Statutes, Chapter 600: Introductory Matters | 7 | 2026-07-15 |
| `code/krs-chapter-605/` | Kentucky Revised Statutes, Chapter 605: Administrative Matters | 25 | 2026-07-15 |
| `code/krs-chapter-610/` | Kentucky Revised Statutes, Chapter 610: Procedural Matters | 54 | 2026-07-15 |
| `code/krs-chapter-615/` | Kentucky Revised Statutes, Chapter 615: Interstate Compacts | 6 | 2012-07-12 |
| `code/krs-chapter-620/` | Kentucky Revised Statutes, Chapter 620: Dependency, Neglect, And Abuse | 72 | 2026-07-15 |
| `code/krs-chapter-625/` | Kentucky Revised Statutes, Chapter 625: Termination Of Parental Rights | 26 | 2026-10-01 |
| `code/krs-chapter-630/` | Kentucky Revised Statutes, Chapter 630: Status Offenders | 19 | 2026-07-15 |
| `code/krs-chapter-635/` | Kentucky Revised Statutes, Chapter 635: Public Offenders | 28 | 2024-07-15 |
| `code/krs-chapter-640/` | Kentucky Revised Statutes, Chapter 640: Youthful Offenders | 13 | 2021-06-29 |
| `code/krs-chapter-645/` | Kentucky Revised Statutes, Chapter 645: Mental Health Act | 31 | 2021-06-29 |
| `code/kre/` | Kentucky Rules of Evidence | 79 | 2021-06-29 |

## Dates

The Commission publishes only the current text, so each act is one version, "oldest version available". A KRS chapter added from 2026-11-06 on is dated by the latest exact Effective date printed among its current section PDFs (else the effective date in the newest History entry); a section printing no exact date is accepted only when every year its History cites is earlier than that date's year. Explicit future and expired variants are left out. The first 38 KRS chapters (500-534, 381, 382, 275) are dated 2026-10-29, the KRS database's update day, and the Constitution 2026-10-29, the day before retrieval; these earlier dates are kept as published. No earlier wording is reconstructed.

## How it is checked

Every version is read back from git on the day it took effect and on the day before (`tools/check_repo.py`) and must match `corpus.json`; the results are in `REPRODUCE.md`. Each section's rebuilt text equals the official PDF's text layer word for word.

## What "author" means

The author of a commit is the law that made the change, with an e-mail address that cannot exist (`<law key>@apps.legislature.ky.gov.invalid`). No dated history is available, so every commit is credited to the publisher as "oldest version available". The committer is always Lexifina.

## Limits

Chapters whose dates or current variants cannot be resolved from the source are held, and chapters holding only repeal, renumbering or supersession notes are left out (see `REPRODUCE.md`). Since 2026-11-30 it also holds Acts of the General Assembly from 1998 (`session-laws/`) and the Kentucky Administrative Regulations (`administrative-code/`, `register/`); earlier or future wording of the statutes is not included.
