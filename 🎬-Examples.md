## Adding tasks
Adding task could be rich as the first entry, but also light, as the others:

![image](https://github.com/user-attachments/assets/055b1905-f160-4a18-ba95-d9ff9840d510)

## Update tasks
Now, we can start grouping tasks into projects, adding tags, which can be useful for tagging a team, a ticket or whatever key word that has some meaning to you. Also, we can add contexts.

![image](https://github.com/user-attachments/assets/c938f880-8641-4dfc-84b7-a9049afe6c2a)

## Display formats

OK, tasks can be displayed in 3 different formats:

### Default

this format shows all relevant data related to tasks formatted to be functional and logical

![image](https://github.com/user-attachments/assets/dc77fe17-6d9a-4f83-86c0-d3fc81ca69c9)

### Compact

Keeps more relevant details about tasks, and hide heavy details like start - end times. Best for clear overview.

![image](https://github.com/user-attachments/assets/f54404c6-e471-4635-bbb8-f8366cbf145e)

### Minimal
This format is suitable for large number of tasks overview, since it is very compact. Also, specifically for tracking duration on tasks.

![image](https://github.com/user-attachments/assets/db55e971-a253-4ff7-b0e3-6789556a1a97)



## Durations

With the flag `-D` we can set the due date and with `-s` and `-E` we could add/change start and end times.

![image](https://github.com/user-attachments/assets/0ed6e2f2-dea3-4162-a788-884b5517bf9a)


If I want to see all tasks with all statuses, there is `-st` flag for showing the statuses. Default is pending, but we will use all here. Also, I would like to see only tasks 1 and 2:

![image](https://github.com/user-attachments/assets/f667c06f-598c-407b-a585-355c226a9e7e)


But, wait a minute... where is duration in working hours ?

We need to define working hours first. It could be different for every day in the week, including weekends. So it is up to you how you will define it.

![image](https://github.com/user-attachments/assets/12b4fc1b-7a17-49a9-a1fa-bb530b2098e3)

Once defined, you may check them:

![image](https://github.com/user-attachments/assets/9a918f1f-6fc0-4d90-bb16-ea82bbb9c686)


Now it should be working...

![image](https://github.com/user-attachments/assets/ceb03cb3-0414-4fd8-9a1e-2cc48f0f2710)


### When I need to wait for something or someone...

What if I have delay in the process ? Let's say I need to wait for someone else to do something before I can continue. Maybe I need to wait for IT department for access to something...
We can define **start waiting** `-sw` and **end waiting** `-ew` times during the task duration:

![image](https://github.com/user-attachments/assets/197c4939-6a14-4de1-a1e3-571a961db51a)


And you may see the different duration now. But working hours are the same. Yes, I want it that way. I might change it later, though.

## Notes
Notes are not the same as task descriptions. They are similar, but notes have timestamps and descriptions and you may enter them as many as you like. Notes are useful for tracking parts of the tasks and saving your personal remarks along the task journey. You may display them (all or n last ones) or not.
Number of notes is unlimited (well, this is not entirely true, since you may hit SQLite limit of 281 terabytes, who knows... Some people are notoholics. There is nothing wrong in that.)

Entering notes

![image](https://github.com/user-attachments/assets/51363fb6-7123-432a-9046-7208b314afc5)

Notes will not be displayed by default. You need to enter the `-n all` flag for showing all notes, or `-n 2` to show only last 2 notes, for example.

![image](https://github.com/user-attachments/assets/24a53fef-dcbb-42fc-bcd0-423e9213abf5)


## Recurrence

Recurrence is available with `-r` for  main recurrence type and `-ri` flags for recurrence interval.

In the next example I will show you how to set recurrence on **Task 5** (ID 5) to repeat every 1 week on Monday, Wednesday and Friday.

![image](https://github.com/user-attachments/assets/7d63d477-6781-4c97-9ea1-2af3347882cb)

Once we set original task with recurrence as completed, a new task with the same attributes, but with different ID would be created on the next date per recurrence. If there are due dates or waiting dates, they will be carry-over to be at same relative distance to the new start date as they were to the original date in previous task.

![image](https://github.com/user-attachments/assets/406f49e7-b603-4bba-bc29-70568ab3a0dc)

Notice, that the **task** with recurrence which started on Monday, once completed will create **a new task** on the next day in recurrence interval (Wednesday) and carry-over due date to be on the same relative distance from start date as the original start-due dates.

![image](https://github.com/user-attachments/assets/2447597d-c74e-4d42-bb35-beb3c7bfb622)

### 💡 Example
Want to track how many time you spend on meetings ? Then you could use recurrence for most of your already scheduled meetings and stand-ups, and after the meeting, marked it with -E (end flag), then filter particular project(s) or task(s) and you will get your durations!


![image](https://github.com/user-attachments/assets/b06c6e2a-52e5-4158-94e2-29772fd5a3f9)

A short video:
[YouTube](https://www.youtube.com/watch?v=GhRzmAXkIoUl)
