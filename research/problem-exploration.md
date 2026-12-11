# Exploring Three Potential Problems

[Research log](research-log.md) | [Sources](sources.md) | [Existing approaches](existing-approaches.md) | [Recommendation](problem-recommendation.md)

## Day 1 — Initial Problem Exploration

### Initial Areas Considered

I considered unreliable school Wi-Fi, classroom air conditioning failures, trash accumulating on school grounds, and unsafe areas surrounding the school. I selected the first three to investigate further.

## Candidate A — Unreliable School Wi-Fi

### Solution-neutral description

Investigate whether students and staff experience unreliable school Wi-Fi that interrupts access to the internet during school-related activities.

### Users, setting, and consequences to investigate

Students and staff using the school's wireless network for school-related work.

The problem occurs in classrooms and other parts of the school while classes are in progress and students need to access the Internet for homework, research, or other schoolwork.

A slow or non-functional wireless network could disrupt students' ability to access required Internet resources.

Internet access is critical to students being able to carry out assignments, and by extension, the learning process. Internet access therefore represents lost learning time.

### Current assumptions

The school's wireless capacity may be limited in number of clients, or its coverage may be patchy.

### Evidence that could confirm or challenge these assumptions

Information from the school's network, along with surveys of students and staff and relevant research, could be used to understand the nature of the problem.

### Supporting research

Research on school connectivity and internet disruptions provides background evidence for investigating this problem [S3](sources.md#s3), [S4](sources.md#s4). However, these sources do not establish that my school's Wi-Fi is unreliable.

## Candidate B — Classroom Air Conditioning Failures

### Solution-neutral description

Investigate whether classroom air conditioning failures cause uncomfortable temperatures that interfere with students' and teachers' ability to concentrate.

### Users, setting, and consequences to investigate

Students and teachers who have to endure classrooms where the air-conditioning fails to function properly.

The problem occurs in classrooms that are not properly cooled by air conditioning, on days when the temperature is high.

High classroom temperatures can cause discomfort and interfere with students' and teachers' ability to concentrate.

Students spend most of their day sitting in classrooms. If the classroom is not comfortable it can be difficult to concentrate.

### Current assumptions

I assume that in some schools there are classrooms where the air conditioning is not functioning satisfactorily.

### Evidence that could confirm or challenge these assumptions

Surveys of students and staff, building temperature data, maintenance logs and research about classroom environments could be used to gauge the nature of the problem.

### Supporting research

Research has examined relationships between classroom ventilation, temperature, and student performance [S2](sources.md#s2). A systematic review also found that higher classroom temperatures were generally associated with poorer academic outcomes, although findings varied between studies [S5](sources.md#s5). These sources do not establish how often air conditioning fails at my school.

## Candidate C — Trash Accumulating on School Grounds

### Solution-neutral description

Investigate why trash accumulates in certain areas of school grounds and whether existing waste disposal and cleanup practices address the problem.

### Users, setting, and consequences to investigate

Students, staff and custodians in or around the school campus.

The problem occurs around the school's eating areas, walkways and other common outdoor areas, particularly during and after the lunch and recess periods.

Litter around the school campus can be unattractive, increase custodial workloads and can attract vermin.

The school campus is used daily by students and staff.

### Current assumptions

I assume that littering occurs because students leave litter and/or refuse containers are not conveniently sited.

### Evidence that could confirm or challenge these assumptions

Campus surveys, custodian and student interviews and research on campus litter could assist in understanding the issue.

### Supporting research

The EPA describes waste reduction and management practices that schools can use [S1](sources.md#s1). Keep America Beautiful examines littering behavior and identifies factors such as receptacle distance and existing litter [S6](sources.md#s6). Additional research discusses behavioral interventions, adaptive cleaning strategies, and anti-litter policies [S7](sources.md#s7), [S8](sources.md#s8), [S9](sources.md#s9). These sources do not establish how much trash accumulates at my school or what causes it.

---

## Day 4 — Comparing the Three Problems

### Evidence-Based Comparison

| Consideration | A: Unreliable school Wi-Fi | B: Classroom air conditioning failures | C: Trash accumulating on school grounds |
|---|---|---|---|
| Evidence of general relevance | Research documents school connectivity limitations and internet disruptions. | Research connects classroom temperature and ventilation with student conditions and academic performance. | Research examines littering behavior, school waste management, and methods for reducing litter. |
| Evidence of a local problem | Not collected. | Not collected. | Not collected. |
| Potential stakeholder access | Could request teacher-approved input from students and school staff. | Could request teacher-approved input from students, teachers, and maintenance staff. | Could request teacher-approved input from students and maintenance staff. |
| Existing approaches | Network management and internet connectivity improvements. | HVAC maintenance, ventilation, and temperature management. | Trash receptacle placement, cleanup schedules, and awareness campaigns. |
| Manageable scope | Could focus on a specific school network or group of classrooms. | Could focus on a limited number of classrooms. | Could focus on specific areas of school grounds. |
| Potential evaluation | Frequency of connection interruptions and reliability of access. | Classroom temperature conditions and frequency of reported problems. | Amount of visible litter and frequency of accumulation in selected areas. |
| Safety and ethics | Network privacy and permission to access network information. | Avoid interfering with HVAC equipment or changing school settings. | Avoid unsafe contact with waste and follow school rules for any observations. |
| Capstone compatibility | Could involve sensing, displaying information, and processing network-related data, but meaningful hardware and actuation roles need further investigation. | Could involve sensing, displaying temperature information, and controlling a physical system, but safety and school approval would be important. | Could involve sensing, displaying information, and physical mechanisms, but the need for a new device has not been established. |

## Tentative Decision

Candidate C, trash accumulating on school grounds, is my tentative leading problem. It has the largest collection of sources among my three candidates and several existing approaches that I can compare. Its scope could also be limited to specific areas of school grounds.

Candidate A, unreliable school Wi-Fi, is my backup. It has research supporting the general issue, but I would need to understand the school's network conditions and obtain appropriate permission before investigating further.

This decision is tentative because I have not collected local evidence confirming which problem is most significant at my school.

## Focused Investigation Question

What factors contribute to trash accumulating in specific areas of school grounds, and how effectively do existing waste disposal and cleanup practices address it?

### Supporting Questions

1. Which areas of school grounds experience the most frequent trash accumulation, and when does it happen?
2. How do trash receptacle locations, cleaning schedules, and individual behavior contribute to the problem?
3. How effective are the existing waste disposal and cleanup practices, and what limitations remain?

## Preliminary Outcome Measures

- **Visible litter:** Amount of litter found in defined school areas during approved observations.
- **Frequency of accumulation:** How often trash appears in the same areas across approved observation periods.
- **Cleanup effectiveness:** Whether selected areas remain clean after existing cleanup procedures.

No numerical targets have been set because I have not collected local data. Any observations or data collection would require teacher approval before implementation.

## Capstone Compatibility Screening

| Required category | Potential relevance to the problem |
|---|---|
| Output/display | Could communicate information about litter conditions or collection status. |
| Manual user input | Could allow an authorized user to enter information or control a system. |
| Automatic sensing | Could detect a relevant environmental condition, if a suitable and reliable method exists. |
| Actuators, mechanisms, and hardware | Could involve a physical mechanism related to waste collection or handling. |
| Logic, processing, and control | Could process information and determine how a system responds to detected conditions or user input. |

Trash accumulation could potentially connect to all five categories, but that does not mean a new device is necessary. I would first need to confirm that a meaningful problem remains after examining existing practices. The final design would also need to be safe, manageable, and justified by the evidence.

No components or product designs have been selected at this stage.
