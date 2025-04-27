# Add GitHub Contribution Graph Component #453

### Issue
The issue being addressed is #453 on the developerFolio GitHub repository, accessible at[ https://github.com/saadpasta/developerFolio/issues/453](https://github.com/saadpasta/developerFolio/issues/453). This issue proposes the enhancement of developerFolio by integrating a component that visually represents a user's GitHub contribution graph. The goal is to provide developers using the portfolio template with an easy way to showcase their contribution activity over the past year, mirroring the familiar contribution graph found on GitHub profiles.

### Requirements
This feature is designed for the web application context of developerFolio. The underlying user story emphasizes the need for developers to effectively communicate their GitHub engagement. Specifically, a developer using developerFolio should be able to effortlessly display their contribution graph, enabling visitors, such as potential employers, to quickly grasp their contribution patterns. The component should dynamically fetch and present contribution data in a clear, visually appealing format and adapt to the portfolio's light and dark themes.

<img width="905" alt="Screenshot 2025-04-24 at 16 40 57" src="https://github.com/user-attachments/assets/eca86fab-e83e-4f03-b560-094532d381f0" />

### Source Code Files
The implementation of this feature involved modifications to existing files and the creation of new files:

##### Files Modified:
- fetch.js: Modified to fetch the GitHub contribution status.
- Main.js: Modified to include the new contribution section in the web portfolio.

##### Files Created:
- Contributions.js: The React component responsible for rendering the GitHub contribution section.
- Contributions.scss: The stylesheet for the Contributions.js component, containing its associated styles.


### Design of the Fix

The design centers around a Contributions React component responsible for fetching, processing, and rendering the GitHub contribution data. This component manages its state using properties like contributions (to store the fetched data), error (to handle potential errors during data retrieval), and isDark (to adapt to the portfolio's theme, obtained from the StyleContext). The component's behavior is driven by methods such as useEffect (which fetches the contribution data upon mounting), getContributionCalendar() (which structures the fetched data for the heatmap), and getColorIntensity() (which determines the color intensity of each contribution square based on the contribution count). The fetched data itself is structured as a JSON object, containing properties like totalContributions, bestStreak, currentStreak, todaysContributions, and a nested contributions object that maps dates to contribution counts. Styling for the component is encapsulated in Contributions.scss, utilizing classes like contributions-container, stat-card, and contribution-graph to control the layout and appearance.

### Source Code Files

The implementation of this feature involves the creation of several new files and the modification of existing ones. The core logic and user interface of the contribution graph reside in src/components/contributions/Contributions.js, while its styling is defined in src/components/contributions/Contributions.scss. Finally, to integrate this component into the portfolio, src/containers/Main.js.


##### Contribution.js

```
import React, {useEffect, useState, useContext} from "react";
import {Fade} from "react-reveal";
import StyleContext from "../../contexts/StyleContext";
import "./Contributions.scss";

const Contributions = () => {
  const [contributions, setContributions] = useState(null);
  const [error, setError] = useState(null);
  const {isDark} = useContext(StyleContext);

  useEffect(() => {
    const getContributions = async () => {
      try {
        const response = await fetch("/contributions.json");
        if (!response.ok) {
          throw new Error("Failed to fetch contributions data.");
        }
        const data = await response.json();
        setContributions(data);
      } catch (err) {
        setError("Failed to load contributions.");
        console.error(err);
      }
    };

    getContributions();
  }, []);

  const getColorIntensity = count => {
    if (count === 0) return 0;
    if (count <= 1) return 1;
    if (count <= 3) return 2;
    if (count <= 5) return 3;
    return 4;
  };

  // Group contributions by week for the heatmap
  const getContributionCalendar = () => {
    if (!contributions) return [];

    const months = [];
    const today = new Date();
    const startDate = new Date();
    startDate.setFullYear(today.getFullYear() - 1); // Show full year of data
    startDate.setDate(today.getDate() + 1); // Include today's date from last year

    const contributionsMap = {};
    Object.entries(contributions.contributions).forEach(([date, day]) => {
      contributionsMap[date] = day.contributions;
    });

    let currentDate = new Date(startDate);
    let currentMonth = null;
    let currentWeeks = [];
    let currentWeek = [];

    // Generate array of all months in order
    const allMonths = [];
    const tempDate = new Date(startDate);
    while (allMonths.length < 12) {
      const monthName = tempDate.toLocaleString("default", {month: "short"});
      if (!allMonths.includes(monthName)) {
        allMonths.push(monthName);
      }
      tempDate.setMonth(tempDate.getMonth() + 1);
    }

    // Initialize empty month data for all months
    allMonths.forEach(month => {
      months.push({
        name: month,
        weeks: []
      });
    });

    // Fill in the actual contribution data
    while (currentDate <= today) {
      const dateStr = currentDate.toISOString().split("T")[0];
      const month = currentDate.toLocaleString("default", {month: "short"});
      const monthIndex = allMonths.indexOf(month);

      if (currentMonth !== month) {
        if (currentMonth !== null && currentWeek.length > 0) {
          currentWeeks.push([...currentWeek]);
          const prevMonthIndex = allMonths.indexOf(currentMonth);
          months[prevMonthIndex].weeks = [...currentWeeks];
        }
        currentMonth = month;
        currentWeeks = [];
        currentWeek = [];
      }

      currentWeek.push({
        date: dateStr,
        count: contributionsMap[dateStr] || 0,
        intensity: getColorIntensity(contributionsMap[dateStr] || 0)
      });

      if (currentDate.getDay() === 6) {
        currentWeeks.push([...currentWeek]);
        currentWeek = [];
      }

      currentDate.setDate(currentDate.getDate() + 1);
    }

    // Add the last week if it exists
    if (currentWeek.length > 0) {
      currentWeeks.push([...currentWeek]);
    }

    // Add the last month's weeks
    if (currentMonth !== null) {
      const lastMonthIndex = allMonths.indexOf(currentMonth);
      if (lastMonthIndex >= 0) {
        months[lastMonthIndex].weeks = [...currentWeeks];
      }
    }

    return months;
  };

  if (error) {
    return <div className="contributions-error">{error}</div>;
  }

  if (!contributions) {
    return (
      <div className="contributions-loading">Loading contributions...</div>
    );
  }

  const calendar = getContributionCalendar();

  return (
    <Fade bottom duration={1000} distance="20px">
      <div className="main" id="contributions">
        <div className="contributions-container">
          <h1 className="contributions-title">GitHub Contributions</h1>

          <div className="stat-cards-container">
            <div className={isDark ? "stat-card dark-mode" : "stat-card"}>
              <h3>Total</h3>
              <div className="stat-value">
                {contributions.totalContributions}
              </div>
              <div className="stat-label">contributions</div>
            </div>

            <div className={isDark ? "stat-card dark-mode" : "stat-card"}>
              <h3>Best Streak</h3>
              <div className="stat-value">{contributions.bestStreak}</div>
              <div className="stat-label">days</div>
            </div>

            <div className={isDark ? "stat-card dark-mode" : "stat-card"}>
              <h3>Current Streak</h3>
              <div className="stat-value">{contributions.currentStreak}</div>
              <div className="stat-label">days</div>
            </div>

            <div className={isDark ? "stat-card dark-mode" : "stat-card"}>
              <h3>Today</h3>
              <div className="stat-value">
                {contributions.todaysContributions}
              </div>
              <div className="stat-label">contributions</div>
            </div>
          </div>

          <div
            className={
              isDark
                ? "contribution-graph-container dark-mode"
                : "contribution-graph-container"
            }
          >
            <h2>Yearly Contribution Activity</h2>
            <div className="contribution-graph">
              <div className="months-labels">
                {calendar.map((month, i) => (
                  <div key={`month-${i}`} className="month-label">
                    {month.name}
                  </div>
                ))}
              </div>
              <div className="days-labels">
                <span>Mon</span>
                <span>Wed</span>
                <span>Fri</span>
              </div>
              <div className="contribution-grid">
                {calendar.map((month, monthIndex) => (
                  <div key={`month-${monthIndex}`} className="month-container">
                    {month.weeks.map((week, weekIndex) => (
                      <div
                        key={`week-${monthIndex}-${weekIndex}`}
                        className="week"
                      >
                        {week.map((day, dayIndex) => (
                          <div
                            key={`day-${monthIndex}-${weekIndex}-${dayIndex}`}
                            className={`day level-${day.intensity}`}
                            title={`${day.date}: ${day.count} contributions`}
                          ></div>
                        ))}
                      </div>
                    ))}
                  </div>
                ))}
              </div>
            </div>
            <div className="contribution-legend">
              <span>Less</span>
              <div className="legend-item level-0"></div>
              <div className="legend-item level-1"></div>
              <div className="legend-item level-2"></div>
              <div className="legend-item level-3"></div>
              <div className="legend-item level-4"></div>
              <span>More</span>
            </div>
          </div>
        </div>
      </div>
    </Fade>
  );
};

export default Contributions;
```

##### Contribution.scss

```
@import "../../_globalColor";

.contributions-container {
  width: 100%;
  padding: 20px;
  margin-top: 50px;
}

.contributions-title {
  font-size: 56px;
  font-weight: 400;
  line-height: normal;
  margin-bottom: 40px;
}

.contributions-loading,
.contributions-error {
  text-align: center;
  padding: 30px;
  font-size: 18px;
  color: $textColor;
}

// Stats cards
.stat-cards-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-bottom: 40px;
}

.stat-card {
  flex: 1;
  min-width: 150px;
  background-color: $lightBackground3;
  border-radius: 10px;
  padding: 20px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;

  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
  }

  &.dark-mode {
    background-color: $darkBackground;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);

    h3,
    .stat-value,
    .stat-label {
      color: $textColorDark;
    }
  }

  h3 {
    font-size: 16px;
    margin: 0 0 10px;
    color: $textColor;
    font-weight: 500;
  }

  .stat-value {
    font-size: 36px;
    font-weight: 700;
    margin: 10px 0;
    color: $textColor;
  }

  .stat-label {
    font-size: 14px;
    color: $subTitle;
    text-transform: uppercase;
  }
}

// Contribution graph
.contribution-graph-container {
  background-color: $lightBackground3;
  border-radius: 10px;
  padding: 25px;
  margin-top: 30px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);

  h2 {
    font-size: 24px;
    margin: 0 0 25px;
    color: $textColor;
    font-weight: 500;
  }
}

.contribution-graph {
  display: flex;
  flex-direction: column;
  width: 100%;
  overflow-x: auto;
}

.months-labels {
  display: flex;
  padding-left: 30px;
  margin-bottom: 10px;
}

.month-label {
  flex: 1;
  text-align: center;
  font-size: 12px;
  color: $subTitle;
}

.days-labels {
  display: flex;
  flex-direction: column;
  font-size: 10px;
  color: $subTitle;
  justify-content: space-between;
  padding-right: 8px;
  height: 90px;
  position: absolute;
  left: 0;
}

.contribution-grid {
  display: flex;
  padding-left: 30px;
  overflow-x: auto;
  min-height: 120px;
  position: relative;
}

.month-container {
  display: flex;
}

.week {
  display: flex;
  flex-direction: column;
}

.day {
  width: 10px;
  height: 10px;
  margin: 2px;
  border-radius: 2px;

  &.level-0 {
    background-color: #ebedf0;
  }

  &.level-1 {
    background-color: #9be9a8;
  }

  &.level-2 {
    background-color: #40c463;
  }

  &.level-3 {
    background-color: #30a14e;
  }

  &.level-4 {
    background-color: #216e39;
  }
}

.contribution-legend {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  margin-top: 15px;
  font-size: 12px;
  color: $subTitle;

  span {
    margin: 0 5px;
  }

  .legend-item {
    width: 10px;
    height: 10px;
    margin: 0 2px;
    border-radius: 2px;
  }
}

// Dark mode overrides
.dark-mode {
  .contribution-graph-container {
    background-color: $darkBackground;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);

    h2 {
      color: $textColorDark;
    }
  }

  .days-labels span,
  .months-labels .month-label,
  .contribution-legend span {
    color: $textColorDark;
  }

  .day {
    &.level-0 {
      background-color: #161b22;
    }
  }
}

// Responsive design
@media (max-width: 768px) {
  .contributions-title {
    font-size: 40px;
    text-align: center;
  }

  .stat-cards-container {
    flex-direction: column;

    .stat-card {
      min-width: 100%;
    }
  }

  .contribution-graph-container {
    padding: 15px;

    h2 {
      font-size: 20px;
      text-align: center;
    }
  }

  .days-labels {
    height: 80px;
  }
}
```

##### fetch.js

```
async function fetchGitHubContributions(username) {
  if (!username) {
    throw new Error("GitHub username is required to fetch contributions.");
  }

  console.log(`Fetching GitHub contributions for ${username}`);
  try {
    const stats = await fetchGitHubStats(username);

    // Optional: Enhance the data with additional information if needed
    // For example, you could add more properties or calculated values here

    fs.writeFileSync(
      "./public/contributions.json",
      JSON.stringify(stats, null, 2)
    );
    console.log("Saved contributions data to public/contributions.json");
  } catch (error) {
    console.error("Failed to fetch GitHub contributions:", error);
  }
}
```

### Submit of the Fix
A [pull request](https://github.com/saadpasta/developerFolio/pull/775) has been submitted to the [developerFolio GitHub repository](https://github.com/saadpasta/developerFolio) to address this issue. The pull request includes the new Contributions component and its integration into the portfolio's user interface. The pull request received feedback from a bot reviewer, and the requested changes were implemented. However, the pull request is currently awaiting further review and acceptance from the project maintainers.
