# 1. Project requirements

| Requirement identifier    | Requirement        | Developed (Yes/No) |
| ------------------------- | --------------------------------------------------------------------------------------------------------------- | --- |
| FN-01                     | The web app shall display logged user's daily habits.                                                           | Yes |
| FN-02                     | The web app shall track habit completion throughout the week.                                                   | Yes |
| FN-03                     | The web app shall provide the users with the ability to create a daily habit.                                   | Yes |
| FN-04                     | The web app shall remind users about their daily habits.                                                        | Yes |
| FN-05                     | The web app shall provide the users with the ability to delete a daily habit that was already created.          | Yes |
| FN-06                     | The web app shall provide the users with the ability to edit a daily habit that was already created.            | Yes |
| FN-07                     | The web app shall provide the user with the ability to prioritize some habits that were already created.        | Yes |
| FN-08                     | After creating a habit the web app shall save it in the database within 1 second                                | Yes |
| FN-09                     | The web app shall support user authentication including sign-up functionality.                                  | Yes |
| FN-10                     | The web app shall provide the users with the ability to logout themselves.                                      | Yes |
| FN-11                     | The web app should collect information from the user’s habits to see which are the most common among the users. | Yes |
| FN-12                     | After a user is registered the web app should create some default habits as recommendation.                     | Yes |
| FN-13                     | The web app should display logged user's weekly habits.                                                         | No  |
| FN-14                     | The web app should provide the users with the ability to create each weekly habit.                              | No  |
| FN-15                     | The web app should provide the users with the ability to delete a weekly habit that was already created.        | No  |
| FN-16                     | The web app should provide the users with the ability to edit a weekly habit that were already created.         | No  |
| FN-17                     | The web app could be able to integrate a calendar from Google calendar API.                                     | Yes |
| FN-18                     | The web app could update a pool of new habits each month for user recommendation using AI                       | No  |
| FN-19                     | If the user pays a membership, the web app could recommend strategies to implement habits powered by AI and based on the user’s data. | No  |
| FN-20                     | The web app should be able to show a streak if they consistently complete all daily habits for 21 days.         | Yes |


# 2. Infographic
![htt](https://github.com/M4C4NO5/NAX/assets/115575442/bfbe467b-e6b8-4cb7-910a-b3ad77d75614)


# 3. System design

## 3.1 Deployment view

![image](https://github.com/M4C4NO5/NAX/assets/115575442/e2fe61f6-b823-4cb7-823e-edd0b8a0dd47)

## 3.2 Implementation view

![image](https://github.com/M4C4NO5/NAX/assets/115575442/237428ec-69e0-4576-af07-4b0e5d5c3ef7)

## 3.3 Data model

![WhatsApp Image 2024-03-14 at 6 18 12 AM](https://github.com/M4C4NO5/NAX/assets/90290136/b68b9b59-b6dd-412e-98a2-4cdedc1c1a81)


# 4. Usability analysis

| Comment     | Possible improvement action | Improvement implementation |
| ------------------------------------------------------------------- | ----------------------------------------- | ----|
| "I'd like if the habits had a description, for more complex habits" | Create a different way to expand on habit | Yes |
| "The habits should have a time range, instead of a static hour"     | Create an hour range for all habits       | Yes |
| "The input to add a habit is not clear of what to add"              | Add a placeholder to the input            | Yes |
| "Habits at the same hour should generate some alert"                | Popup when creating overlapping habit     | Yes |

# 5. Future work

In the near future we are going to develop all the requirements we decided were not needed for the MVP, starting with the Weekly habits, after developing the weekly habit view and creating, deleting and editing weekly habits, we will implement AI to support habit recommendation and strategies.

# 6. Repository
https://github.com/M4C4NO5/NAX/

# 7. Video

https://youtu.be/nxK_bnAk1C8

