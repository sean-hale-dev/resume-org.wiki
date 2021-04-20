# Example Searches for the Resume Searcher
Logical operators can be difficult to grasp at first. Here are some example searches that can be used as a baseline.

For the purposes of demonstration, "ExampleSkill" will be used as the name of a skill that is desired.

To see all employees who have the skill:
> ExampleSkill

To see all employees who do not have the skill:
> !ExampleSkill

To see all employees who have the skill, as well as another skill:
> ExampleSkill & Skill2

To see all employees that have the skill, or a substitute skill:
> ExampleSkill | Skill2

Parentheses should be used, similarly to in math (PEMDAS), to group specific items of searches as they get more complicated.

To see all employees that have either one skill or another, but not a third skill:
> (ExampleSkill | Skill2) & !Skill3

To see all employees that have either one skill or another, but not both, use XOR: 
> ExampleSkill * Skill2

