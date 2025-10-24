# Habit Tracker

A Python-based habit tracking application with a graphical user interface built using Tkinter. This application helps you create, manage, and track your daily and weekly habits with streak tracking and analytics.

## Features

- **Create Habits**: Add new daily or weekly habits
- **Complete Tasks**: Mark habits as completed to build streaks
- **Delete Habits**: Remove habits you no longer want to track
- **View Habits**: List all your habits with details
- **Streak Tracking**: Monitor your longest streaks for individual habits or across all habits
- **Analytics**: Get insights about your habit tracking progress
- **Broken Habit Detection**: Automatically identify habits with broken streaks

## Requirements

- Python 3.6 or higher
- tkinter (usually included with Python)

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/habit-tracker.git
   cd habit-tracker
   ```

2. No additional dependencies are required - the application uses only Python standard library modules.

## Usage

### Running the Application

To start the habit tracker GUI:

```bash
python habit_gui.py
```

### Command Line Interface

You can also use the habit tracker programmatically:

```python
from habit_tracker import HabitTracker

# Create a tracker instance
tracker = HabitTracker()

# Create a new habit
tracker.create_habit("Exercise", "daily")

# Complete a task
tracker.complete_task("Exercise")

# Get all habits
habits = tracker.get_all_habits()
```

## File Structure

- `habit_gui.py` - Main GUI application using Tkinter
- `habit_tracker.py` - Core habit tracking logic and data management
- `test_habit_tracker.py` - Unit tests for the habit tracker
- `habit_data.json` - Data storage file (created automatically)

## Features in Detail

### Habit Management
- Create habits with custom names and periodicity (daily/weekly)
- Delete habits you no longer want to track
- View detailed information about each habit

### Streak Tracking
- Automatic streak calculation when completing tasks
- View longest streaks for individual habits
- Compare streaks across all habits

### Analytics
- Get all tracked habits
- Filter habits by periodicity
- Identify broken habits (habits not completed within expected timeframe)
- View longest run streaks

### Data Persistence
- All data is automatically saved to `habit_data.json`
- Data persists between application sessions
- Reset functionality to clear all data

## Testing

Run the unit tests to verify functionality:

```bash
python test_habit_tracker.py
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

This project is open source and available under the MIT License.
