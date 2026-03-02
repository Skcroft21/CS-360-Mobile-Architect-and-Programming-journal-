Project Three Portfolio Reflection – Daily Weight Tracker App
Summary of App Requirements and Goals

For Project Three, the goal was to build a fully functional Android application that included secure login, persistent data storage, CRUD operations, and runtime permissions. I developed a Daily Weight Tracker app that allows users to create an account, log in, add weight entries, update or delete entries, and receive an SMS notification when they reach their goal weight.

The main user need this app addresses is simplicity. I wanted the user to be able to log in securely and quickly record their weight without unnecessary steps. The app focuses on tracking progress toward a goal in a clear and organized way.

Screens, Features, and User-Centered Design

The app includes a login screen, registration screen, a main screen that displays weight entries in a grid layout, and an add/edit screen. There is also a settings option for setting a goal weight and phone number for SMS notifications.

When designing the UI, I kept things simple and functional. I focused on making sure buttons were clearly labeled and navigation was straightforward. The grid layout allows users to easily see past entries at a glance. I didn’t try to overcomplicate the design with extra features. Instead, I focused on making sure the app was intuitive and easy to use.

Approach to Coding

I approached development in an iterative way. I focused on getting core functionality working first—especially the database and CRUD operations—before worrying about cosmetic improvements. I organized my code into packages (ui, data, model, util) to keep everything structured and easier to manage.

When problems came up, I worked on one issue at a time instead of trying to fix everything at once. For example, I had to carefully debug the update functionality to make sure it edited an existing record instead of creating a new one. This step-by-step approach helped me stay organized and prevented things from getting overwhelming.

Testing and Debugging

I tested frequently using the Android Emulator. After almost every change, I ran the app to make sure nothing broke. I specifically tested login functionality, adding entries, updating entries, deleting entries, and how the app behaved when SMS permissions were denied.

Testing was important because it revealed small mistakes that could cause larger issues. For example, incorrect IDs in XML files or small logic errors could prevent features from working properly. Regular testing helped me catch those problems early and fix them before moving forward.

Innovation and Challenges

One of the biggest challenges was getting the update feature to work correctly without breaking the add feature. At one point, updating a record would insert a new entry instead of modifying the existing one. Fixing this required careful attention to how record IDs were passed and handled in the database.

I also had to think about how the app should behave if a user denied SMS permission. Making sure the app continued to function normally without that feature required extra logic and testing.

Demonstration of Skills

I feel I was particularly successful in implementing the SQLite database and managing persistent data. Handling login validation, CRUD operations, and runtime SMS permissions demonstrated my understanding of how real-world Android apps manage user data securely.

Overall, this project helped me move beyond just “making an app work” and toward building something structured, organized, and ready for real-world use. It gave me experience thinking about user needs, security, testing, and long-term maintainability—all of which I can apply in future projects and professional work.
