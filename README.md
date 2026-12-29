# Weekly Mileage Planner

Plan a week of running: set a goal, fill in the days you already know, and split the rest evenly across the open days.

**[Open the planner](https://pierceseigne.com/running-utilities/#weekly-mileage)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/planner-dark.png">
  <img src=".github/images/planner-light.png" alt="A 50-mile week in the planner, with a bar chart of miles per day" width="700">
</picture>

## How it works

1. Enter your **goal mileage** for the week.
2. Enter the runs you have planned, such as a 10-mile workout on Tuesday and a 14-mile long run on Saturday.
3. Click **Distribute Remaining Mileage**. The miles left are divided equally among the days you left blank. A day set to `0` stays a rest day.

The bar chart updates as you type. The page follows your system's light or dark theme, and the button in the corner switches it.

## Run it locally

There is nothing to install or build. Clone the repository and open `index.html` in a browser. Chart.js loads from a CDN, so the chart needs an internet connection.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and theme toggle |
| `engine.js` | Mileage calculations and chart |
| `styles.css` | Layout and light and dark themes |

Built with HTML, CSS, JavaScript, and [Chart.js](https://www.chartjs.org/).

## Related

[Running Utilities](https://github.com/pseigne/running-utilities) puts this planner and the [Track Split Calculator](https://github.com/pseigne/track-split-calculator) on one page.
