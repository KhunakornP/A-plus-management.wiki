# Iteration 4 plans

## Goals
The goal of the fourth iteration of A+ management is to gather data for the A level calculator and build a basic page for the calculator.
As well as continue work on the burndown chart page. Add Linting and update the test suite for JS. And add error handling for the frontend.

## Milestones
1. all used xlsx data from the mytcas website is stored in the database.
1. A basic template for the calculator page is created.
1. At least 5 more test cases for JS is created.
1. A CI for linting JS is created as well as a Style guide for JS.
1. The calculator can correctly calculate scores.

## Features
1. The calculator can be viewed and display appropriate fields.
1. The calculator can calculate scores when the user manually input score weights.
1. The calculator can select University and Major for data analysis (But does nothing with this information yet).
1. A result page for the calculator where the user can view their total score.
1. When a User creates an invalid task, event, or taskboard they are notified with a message.
1. The burndown chart can toggle event start dates.
1. The burndown chart can calculate the needed velocity in order to finish on a given deadline/event.

## Acceptance criteria
1. The calculator has fields for all criterion required for applying to a major.
1. The calculator correctly calculates the scores given that the score weights are correct.
1. The burndown chart correctly calculates the work required to finish on time.