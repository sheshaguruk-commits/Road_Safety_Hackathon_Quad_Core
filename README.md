# ROADPULSE AI — Road Safety Demo

ROADPULSE is a simple web app that lets people report near-misses and road problems. It compares reports with the number of trips on each road. This helps show which roads may need to be checked first.

**This is a student project demo.** It uses sample information and simple score rules. It does not use a trained AI model, live phone sensors, or live traffic information yet.

## Open the app

You do not need to install anything.

1. Download this project or clone the repository.
2. Open `index.html` in Chrome, Edge, Firefox, or another modern browser.
3. The app will open and you can try the demo.

You can also run a small local web server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## What you can do

- **Home:** See sample road scores and recent reports.
- **Report a road problem:** Add a report about a near-miss, sudden braking, a possible pothole, or something blocking the road.
- **Road safety levels:** Compare reports with the number of trips counted on each sample road.
- **Add trip counts:** Add more trips to a road so its score can be updated.
- **Create a task:** Add a task for a road-safety team to check a road.
- **Update a task:** Mark a task as in progress or done.
- **Download your data:** Save the information in a `.json` data file.
- **Add sample data:** Use the button on the home page to add more made-up reports and trips.

## How the road score works

The app gives points to each report. A more serious report gets more points. It then compares the points with the number of trips on that road.

```text
Road score = report points ÷ number of trips × 1,000
```

The score is capped at 100. The app uses these levels:

- **Low:** below 25
- **Medium:** 25 to 54
- **High:** 55 or above

These numbers are only simple demo rules. They have not been tested as an official road-safety measure. A high score means that a road may need a closer look. It does not mean an accident will happen.

## Sample information and privacy

- The road names, map drawing, reports, and trip counts shown when the app first opens are sample information. They are not real road locations in Chennai.
- New reports and changes are saved in your browser on your device.
- This version does not send information to a server.
- This version does not ask to use your GPS, camera, microphone, or phone movement sensors.
- Do not enter names, phone numbers, vehicle numbers, or other personal information.
- Do not use the report form while driving.

## What this version does not do yet

This version is a working web app demo. It does not yet:

- find near-misses automatically using phone sensors;
- use a trained AI model to study sensor data;
- check live traffic or real road conditions;
- check whether reports came from different people;
- send reports to a real road-safety team;
- create user accounts or give different access to staff;
- contact police, ambulances, or emergency services.

Do not use this demo to control traffic or make emergency decisions.

## Ideas for the next version

1. Add a server and shared database so approved users can see reports.
2. Build a phone app that collects sensor information only after the user agrees.
3. Train and test an AI model using real data collected with permission.
4. Add checks to find false or repeated reports.
5. Add a real map with checked road locations.
6. Let approved road-safety staff review reports and update tasks.
7. Compare reports before and after road repairs to see whether conditions improve.

## Project files

```text
Road_Safety_Hackathon_Quad_Core/
├── index.html   # The web app (HTML, CSS, and JavaScript)
├── README.md    # This guide
└── .gitignore   # Files Git should ignore
```

## Project goal

**ROADPULSE AI — Spot danger early. Help make roads safer.**

The aim is to help people report road problems and help road-safety teams find places that may need attention before a serious accident happens.
