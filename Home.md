Welcome to the EmployeeTimesheetManager wiki!

Project Name: Employee Timesheet

Description: User can enter daily time sheet on each projects.

Requirements:

1) Employee  - fields - name, employee_id, email, dob, address, profile_pic. 
2) Project - fields - name, start_date
3) Timesheet - UI
     It does not require authentication. There should be 2 links.
     a) Link 1 - My profile - User Can add/edit the details including profile pic.
     b) Link 2 - Timesheet - Default date should be today's date. It should be a table and show last 4 day's data as below. User can edit hours and once it is saved Total & Grand Total should be updated. Maximum hour per day is 8 hours. 

User1    	

Date : 04/08/2017	
Project	Tue - 01/08	Wed - 02/08	Thu - 03/08	Fri - 04/08	Total
Project 1	0	6	0	8	14
Project  2	5	2	6	0	13
Grand Total	5	8	6	8	27

4) Write at least 3 functional test cases using RSpec. 

5) Write SQL to find the total hours and the percentage of time spent for a user on each projects
    eg: User1 - Project1 - 10 hours - 67%
           User1 - Project2 - 5 hours - 33%
           User2 - Project1 - 8 hours - 100%
           User3 - Project2 - 6 hours - 100%
