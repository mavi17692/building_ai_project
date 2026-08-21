# Smart Study Planner

Final project for the Building AI course.

## Summary

Smart Study Planner is an AI-based study recommendation system that helps students decide what subject to study next. It calculates a priority score using performance, difficulty, time since last study, and available study time.

## Background

Students often have several subjects to study but limited time. It can be difficult to decide which subject deserves attention first.

The project aims to solve this problem by automatically calculating a priority score for each subject.

The system considers factors such as:

* current performance
* difficulty of the subject
* time since the subject was last studied
* amount of available study time

The main idea is that students should spend more time on subjects where they are struggling or which they have not studied recently.

This project is interesting because it demonstrates how a simple AI model can turn several pieces of information into a useful recommendation.

## How is it used?

The student enters information about their subjects.

For example:

| Subject | Performance | Difficulty | Days since studied |
|---|---:|---:|---:|
| Mathematics | 65 | 8 | 4 |
| Physics | 80 | 7 | 2 |
| Biology | 55 | 6 | 7 |
| History | 90 | 4 | 1 |

The program calculates a priority score for every subject.

The subject with the highest score is recommended as the next subject to study.

For example:

```text
Recommended subject: Biology

Reason:
- Low current performance
- Has not been studied for 7 days
- Needs more attention