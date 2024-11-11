# Iteration 6 plans

## Goals
The goal of the fifth iteration of A+ management is to finish up the calculator's calculation logic and database. Another major goal is to finish the dashboard as well as the user profile page.

## Milestones
1. The calculator can calculate scores for a selected major
1. The calculator page remembers the latest scores of the User
1. The velocity calculation for the burndown chart is correct for aggregated data.

## Features
1. An API for calling data for the burndown chart is created
1. The calculator can compute scores according to the given criteria
1. The results of the calculator shows a breakdown of the total score and key subjects that affect the score.
1. The User can select most majors currently available in the Tcas system
1. User can set their parents on the profile page.
1. The burndown chart gives a reasonable estimate for a given taskboards velocity.

## Acceptance criteria
1. The calculator correctly computes the total score from the given score weights
1. The calculator saves the most recent information from the user
1. The user can edit details about themselves in the profile page as well as set their parents.
1. The user can have multiple parents.
1. The burndown chart only shows relevant history for the month
1. The burndown chart has defaults for when data is empty
1. The burndown chart correctly calculates the needed velocity for a deadline or event