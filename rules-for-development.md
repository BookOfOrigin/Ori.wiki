This is where I rant at everyone about my standards for programming. Feel free to consult me, disagree with me or bitch me out. Them's the breaks folks.

1. Select * is a bug.
2. Commit early, commit often.
3. Create branches for large changes.
4. Comments. Nuff said.
5. Functions should do ONE thing. Functions over 15(ish) lines are probably doing more than one thing.
6. Classes should manage ONE thing. EG: User, File, Process, etc...
7. Use strictness on your checks. Using == or != is a bug. You must use === or !==.
8. Controller functions MUST only display one data type (EG: html or json) and should call Layout::Get()->Display() on one file.
9. Magic numbers or magic strings MUST be settings or constants. Settings if it's remotely possible this value will ever change.
10. Use static paths when possible. /templates/images/image.png
11. You MUST separate your model from your view from your controller. Mixing these isn't acceptable.
12. Ask if you get stuck or have questions. I hate losing a day of work to someone bashing their head on a wall. It's just not fun :)
13. Processing should NOT happen in template files. If you need a special view pass an object with a function you want to call in the template file. 
14. There are no routine errors, notices or "bugs". The code must execute on the highest strictness settings.
15. Delete is a status, not an action. This means all database tables need a deleted flag.
16. All tables must have: ID, Deleted, Genesis, Mutation
17. Functions should have one return type (bool, int, string, etc...). Having a function return null or a value is acceptable.
18. ???
19. Profit!