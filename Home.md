Welcome to the FlippetyFloppety wiki!

Platform:
The CS Ugrad Oracle installation and JDBC

Functionality:
     Our system has two forms of users: Researchers and Supervisors.  Researchers can update the system by removing consumable items.  Researchers also keep lab books related to the work done in the experiment.  Supervisors can update the system in ways similar to Researchers, with the added ability to introduce forms of equipment into the system.  Supervisors can also create new users.  Both types of users will have the ability to query the database, searching for any relevant information concerning the inventory.  This would involve queries like looking for experiments that used a particular item, looking for expiry dates and inspection dates of equipment and updating the equipment, and retrieving empty items.  One important query is checking the location of each inventory item.
     See attached for a draft of possible functions for users, as well as possible queries.

Data:
     See attached copy from the schema checkpoint.

Division of Labor:
     Our plan is to work from the bottom up in sprints: working from the creation of the database up to the UI development, refactoring as we work.  With this strategy in mind, our plan is not to divide work by application. We would likely split the work by milestone during each sprint, or work in a pair programming fashion during each sprint.
     11th: database done (hard deadline)
     18th: internal structure (soft deadline)
     25th: UI (soft deadline)
     1st: Testing/buffer space (hard deadline)
     Weekly scrum meetings on Fridays