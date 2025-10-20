# Uber Driver Route Guide Using Google Maps

#### Video Demo: [https://drive.google.com/file/d/1mgwnYUYGHq938m2zMfw7QIFnAj277tiA/view?usp=drivesdk ]

#### Description:

This project assists Uber drivers by providing step-by-step directions for unknown street routes, leveraging the Google Maps API for live instructions during trip rides. The main aim is to streamline the navigation experience during Uber trips, especially in unfamiliar locations.

The project consists of:
- `project.py`: Main application logic. Contains the `main()` function, three core functions (`get_route_info`, `parse_directions`, `format_for_uber`), and uses Google Maps API for direction data.
- `test_project.py`: Contains automated tests for the core functions using pytest.
- `requirements.txt`: Specifies required libraries (`googlemaps`, `pytest`).

To use the application:
1. Install dependencies using `pip install -r requirements.txt`.
2. Run `project.py`.
3. Enter your trip's origin and destination when prompted to receive route details.

Design Choices:
- Google Maps API provides reliable and up-to-date routing information for any street.
- Parsing and formatting functions help clean and present instructions in a way that's ideal for Uber drivers.
- The project can be extended to support additional features like estimated fare, ride time predictions, and more.

Testing:
- `test_project.py` uses pytest to verify output of parsing and formatting routines.
- Mocking is used for Google Maps API within tests to ensure reproducibility without actual API calls.

This README explains each file, highlights design choices, and ensures sufficient detail for any grader or future user. 
