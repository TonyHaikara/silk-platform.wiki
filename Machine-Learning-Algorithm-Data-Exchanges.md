Due to the huge amount of (non-intrusive) data we expect to collect through this project, we rely on Machine Learning (ML) algorithms to provide useful recommendations to the final users regarding the best training they can follow to obtain the skills required to get into their dream job.

This document describes the information we expect to provide the ML algorithm and what we expect in return.

There are 2 topics, one major, one minor, for which we expect insightful results from the ML algorithm: training recommendations and job opportunities matching.

# Training recommendations

## Feeding data to ML

Based on the information we collect from the final users, we can provide the ML algorithm with the following information.

| Info | Description (optional)  |
| ---- | ----------------------- |
| User ID | |
| Year of birth | |
| City and country of residency | |
| Acceptable commute distance | (`up_to_distance` field) The number of kilometers from his/her residency where the user is willing to travel for work of training |
| Skills acquired through jobs | |
| Skills acquired through training | |
| Skills personally reported as acquired | |
| Previous ocupations | |
| Current occupation | |
| Training(s) followed | Training details provided separately? |
| Score given to followed training (expressing preference) |
| Dream occupation | {including skills required for that occupation} |
| Job openings | Details on job openings in this dream occupation |
| Professional experience | Number of years since this person started his/her professional life |

## Obtaining insightful data back from ML

| Info | Description (optional) |
|---|---|
| User ID | |
| Recommended training | List of recommend training sessions, by level of confidence |
| # of vacancies | The number of vacancies for this dream ocupation currently opened, by distance from the user |

# Job vacancies

## Feeding data to ML

| Info | Description (optional)  |
| ---- | ----------------------- |
| User ID | |
| Year of birth | |
| City and country of residency | |
| Acceptable commute distance | (`up_to_distance` field) The number of kilometers from his/her residency where the user is willing to travel for work of training |
| Skills acquired through jobs | |
| Skills acquired through training | |
| Skills personally reported as acquired | |
| Previous ocupations | |
| Current occupation | |
| Training(s) followed | Training details provided separately? |
| Score given to followed training (expressing preference) |
| Dream occupation | {including skills required for that occupation} |
| Professional experience | Number of years since this person started his/her professional life |


## Obtaining insightful data back from ML
