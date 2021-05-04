# Example Searches for the Resume Searcher
Logical operators can be difficult to grasp at first. Here are some example searches that can be used as a baseline.

For the purposes of demonstration, "ExampleSkill" will be used as the name of a skill that is desired.

To see all employees who have the skill:
> ExampleSkill

All employees who do not have the skill:
> !ExampleSkill

All employees who have the skill, as well as another skill:
> ExampleSkill & Skill2
And this can be extended indefinitely: you can put in 5 skills all separated with an & to get people with all of those skills

All employees that have the skill, or a substitute skill:
> ExampleSkill | Skill2

Parentheses should be used, similarly to in math (PEMDAS), to group specific items of searches as they get more complicated.

All employees that have either one skill or another, but not a third skill:
> (ExampleSkill | Skill2) & !Skill3

All employees that have either one skill or another, but not both, use XOR: 
> ExampleSkill * Skill2

All employees that have at least one skill from each group
> (ExampleSkill | ExampleSkill2) & (ExampleSkill3 | ExampleSkill4)

All employees that have at least one skill from each group
> (ExampleSkill | ExampleSkill2) & (ExampleSkill3 | ExampleSkill4)


