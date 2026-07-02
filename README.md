# GigHub API Project

This is my backend project for the GigHub platform, which helps freelancers around Nairobi find gigs from clients. Built using FastAPI.

## My Assignment Parameters
* Name: [Ruth Njeri]
* Admission: C027-01-0888/2024
* Total Gigs: 13 items in the database array
* Assigned Categories:  Development,Design, and Writting
* Currency Used: KES

## Features

- View all gigs
- Filter gigs by category and budget
- View a gig by ID
- Search gigs by title
- Create a new gig
- Update a gig's budget or status
- Delete a gig

## Technologies Used

- Python
- FastAPI
- Pydantic
- Uvicorn

## How to Boot the App
Open the project directory terminal in VS Code and run:
uv run uvicorn main:app --reload

Then open your browser at http://127.0.0.1:8000/docs to view the interactive swagger layout interface.