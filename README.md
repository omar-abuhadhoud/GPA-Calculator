# GPA Calculator

A Windows desktop app for working out your GPA before grades come out. You sign up
with your university and major, add the courses you're taking this semester with the
grades you expect, and it calculates your new cumulative GPA.

## What it does

- Lists only the courses from your major's plan that you can take, based on what you've already passed.
- Uses your university's own grade scale to convert letter grades to points.
- Handles retakes: a retaken course only replaces the old grade if the new one is higher,
  and its hours aren't counted twice.
- When you save a calculation, those grades become part of your record, so next time it
  starts from your saved GPA and hours.
- Shows a course's prerequisites and which courses it unlocks, your past attempts at a
  course, and all your passed courses (filterable by name, course number or grade).
- Passwords are hashed with BCrypt. "Remember me" stores the login encrypted with Windows DPAPI.

## How it's built

C# and Windows Forms on .NET Framework, with SQL Server through ADO.NET. The solution
has three projects: the UI (`GPA_Calculator`), business logic (`GPA_CalculatorBusiness`)
and data access (`GPA_CalculatorDataAccess`). Most of the course rules (prerequisites,
retakes, hour totals) are SQL functions in the database.

## Running it

1. Restore `GPA_CalculatorDataAccess/GPACalculator.bak` in SQL Server as a database named `GPACalculator`.
2. Change the connection string in `GPA_CalculatorDataAccess/clsDataAccessSettings.cs` to match your server.
3. Open `GPA-Calculator.sln` in Visual Studio, restore the NuGet packages and run the `GPA_Calculator` project.
