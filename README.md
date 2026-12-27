# Airport Distance Map

## Overview
The Airport Distance Map project is a web application that helps users visualize the distances between various airports around the world. It provides an interactive map interface where users can select two different airports and instantly see the distance between them on the map.

## Features
- User-friendly interface: The application offers an intuitive and easy-to-use interface, allowing users to navigate and interact with the map effortlessly.
- Interactive map: Users can zoom in/out, pan, and click on airports to view their details.
- Distance calculation: The application calculates the straight-line distance between two selected airports and displays it on the map.
- Airport information: Users can click on airports to view additional information such as the airport name, location, and IATA code.

## Technologies Used
- HTML5
- CSS3
- JavaScript
- Leaflet.js: Open-source JavaScript library for interactive maps
- Airport API: Provides airport data (name, location, IATA code, etc.)

## Setup
To run the Airport Distance Map project locally, follow these steps:
1. Clone the repository: `git clone https://github.com/AndyMagwayer/Airport-distance-map.git`
2. Open the project folder.
3. Open `index.html` in a web browser.

## Usage
1. Upon opening the application, a world map will be displayed with markers representing various airports.
2. To view the distance between two airports, simply click on any two markers on the map.
3. The distance will be calculated and displayed as a straight-line on the map.
4. Additional information about each airport can be viewed by clicking on the respective marker.

## Contributing
Contributions to the Airport Distance Map project are welcome. If you find any issues or want to enhance the application, please create an issue or submit a pull request on the GitHub repository.

## License
This project is licensed under the [MIT License](https://github.com/AndyMagwayer/Airport-distance-map/blob/main/LICENSE).

## Contact
For any inquiries or feedback, please contact the project maintainer:  
Andy Magwayer - [andymagwayer@gmail.com]

## Make marker selection independent of mouse-only events

The marker wrappers in [index.html](index.html) use `@mousedown` and airport ranges use `mousemove`, `mouseup` and `mouseleave`; the static markup does not supply explicit keyboard controls. To adapt this map for keyboard access, provide two labeled airport selectors (origin and destination) and update the distance and marker selection through the same state model. The local script is empty, so this is a proposed integration check rather than an implemented control.
