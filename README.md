## Reviews Carousel

Testimonial carousel component: step through customer reviews with next, previous and random controls.

- Live app: https://sairohitp.github.io/reviews-carousel/
- Project page: https://sairohitp.github.io/reviews-carousel/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Next and previous review controls
- Random review button
- Reviewer photo, name, role and quote

### Tech stack

HTML, CSS and vanilla JavaScript.

### About this project

#### Overview

The tool showcased is a review-card-scroll system, that is just a component compared to an actual, largly functining website. It allows the user to glide through different user reviews and testimonials. It is built in a simple manner in-order to showcase as a home project.

p.s the images takes some time to load the first time. once it stores in you cache, the experience becomes smoother. but hey, that depends totally on your internet speed. hence the p.s. #cachingTheRealOG

### Run locally

| Task | Command |
|---|---|
| Open the app | `python3 -m http.server 8000`, then visit http://localhost:8000 |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `README.md` | This file |
| `about.html` | File |
| `index.css` | File |
| `index.html` | App entry page |
| `index.js` | File |
