# main.py
from kivy.app import App
from kivy.uix.screenmanager import ScreenManager, Screen
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.progressbar import ProgressBar
from kivy.uix.popup import Popup
from kivy.clock import Clock
from kivy.core.window import Window
from datetime import datetime
import json, os, random

# -------------------------
# Window Size (for testing)
# -------------------------
Window.size = (400, 700)

# -------------------------
# Data File
# -------------------------
DATA_FILE = "tracker_data.json"

def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r") as f:
            return json.load(f)
    else:
        return {
            "study_hours": 0,
            "exercise_hours": 0,
            "points": 0,
            "level": "Bronze",
            "daily_log": {},
            "streak": 0
        }

def save_data(data):
    with open(DATA_FILE, "w") as f:
        json.dump(data, f, indent=4)

# -------------------------
# Gamification
# -------------------------
LEVELS = ["Bronze", "Silver", "Gold", "Titanium", "Master", "Grand Master"]
STUDY_POINTS = 10  # per hour
EXERCISE_POINTS = 5  # per hour

def update_level(points):
    if points < 100:
        return "Bronze"
    elif points < 250:
        return "Silver"
    elif points < 500:
        return "Gold"
    elif points < 800:
        return "Titanium"
    elif points < 1200:
        return "Master"
    else:
        return "Grand Master"

# -------------------------
# Popup for Level Up
# -------------------------
def show_levelup_popup(new_level):
    popup = Popup(title='LEVEL UP! 🎉',
                  content=Label(text=f"Congratulations! You reached {new_level} level."),
                  size_hint=(0.8, 0.4))
    popup.open()

# -------------------------
# Dashboard Screen
# -------------------------
class DashboardScreen(Screen):
    def on_enter(self):
        self.clear_widgets()
        data = load_data()
        layout = BoxLayout(orientation="vertical", padding=10, spacing=10)

        # Title
        layout.add_widget(Label(text="📊 Body & Study Tracker", font_size=24, bold=True))

        # Stats
        layout.add_widget(Label(text=f"Level: {data['level']}"))
        layout.add_widget(Label(text=f"Points: {data['points']}"))
        layout.add_widget(Label(text=f"Study Hours: {data['study_hours']}"))
        layout.add_widget(Label(text=f"Exercise Hours: {data['exercise_hours']}"))
        layout.add_widget(Label(text=f"Daily Streak: {data.get('streak',0)}"))

        # Progress Bar
        progress = ProgressBar(max=1000, value=data['points'])
        layout.add_widget(Label(text="Progress to next level:"))
        layout.add_widget(progress)

        # Buttons
        layout.add_widget(Button(text="📝 Study Tracker", on_press=lambda x: self.manager.current="study"))
        layout.add_widget(Button(text="💪 Exercise Tracker", on_press=lambda x: self.manager.current="exercise"))
        layout.add_widget(Button(text="📅 Plans", on_press=lambda x: self.manager.current="plans"))
        layout.add_widget(Button(text="📊 Summary", on_press=lambda x: self.manager.current="summary"))

        self.add_widget(layout)

# -------------------------
# Study Screen
# -------------------------
class StudyScreen(Screen):
    def on_enter(self):
        self.clear_widgets()
        layout = BoxLayout(orientation="vertical", padding=10, spacing=10)

        layout.add_widget(Label(text="📝 Study Tracker", font_size=24))

        self.subject_input = TextInput(hint_text="Enter Subject/Topic", multiline=False)
        layout.add_widget(self.subject_input)

        self.hours_input = TextInput(hint_text="Enter Hours Studied", multiline=False, input_filter='float')
        layout.add_widget(self.hours_input)

        layout.add_widget(Button(text="Log Study", on_press=self.log_study))
        layout.add_widget(Button(text="⬅️ Back to Dashboard", on_press=lambda x: self.manager.current="dashboard"))

        self.add_widget(layout)

    def log_study(self, instance):
        subject = self.subject_input.text
        try:
            hours = float(self.hours_input.text)
        except:
            hours = 0

        if hours <= 0 or subject.strip()=="":
            popup = Popup(title="Error", content=Label(text="Enter valid subject and hours"), size_hint=(0.8,0.4))
            popup.open()
            return

        data = load_data()
        data['study_hours'] += hours
        data['points'] += int(hours * STUDY_POINTS)
        old_level = data['level']
        data['level'] = update_level(data['points'])

        # Daily log
        today = datetime.now().strftime("%Y-%m-%d")
        if today not in data['daily_log']:
            data['daily_log'][today] = {"study":0,"exercise":0}
            data['streak'] = data.get('streak',0)+1  # daily streak
        data['daily_log'][today]['study'] += hours

        save_data(data)

        if old_level != data['level']:
            show_levelup_popup(data['level'])

        self.manager.current = "dashboard"

# -------------------------
# Exercise Screen
# -------------------------
class ExerciseScreen(Screen):
    def on_enter(self):
        self.clear_widgets()
        layout = BoxLayout(orientation="vertical", padding=10, spacing=10)

        layout.add_widget(Label(text="💪 Exercise Tracker", font_size=24))

        self.exercise_input = TextInput(hint_text="Enter Exercise Name", multiline=False)
        layout.add_widget(self.exercise_input)

        self.hours_input = TextInput(hint_text="Enter Hours / Time spent", multiline=False, input_filter='float')
        layout.add_widget(self.hours_input)

        layout.add_widget(Button(text="Log Exercise", on_press=self.log_exercise))
        layout.add_widget(Button(text="⬅️ Back to Dashboard", on_press=lambda x: self.manager.current="dashboard"))

        self.add_widget(layout)

    def log_exercise(self, instance):
        exercise = self.exercise_input.text
        try:
            hours = float(self.hours_input.text)
        except:
            hours = 0

        if hours <=0 or exercise.strip()=="":
            popup = Popup(title="Error", content=Label(text="Enter valid exercise and hours"), size_hint=(0.8,0.4))
            popup.open()
            return

        data = load_data()
        data['exercise_hours'] += hours
        data['points'] += int(hours * EXERCISE_POINTS)
        old_level = data['level']
        data['level'] = update_level(data['points'])

        # Daily log
        today = datetime.now().strftime("%Y-%m-%d")
        if today not in data['daily_log']:
            data['daily_log'][today] = {"study":0,"exercise":0}
            data['streak'] = data.get('streak',0)+1
        data['daily_log'][today]['exercise'] += hours

        save_data(data)

        if old_level != data['level']:
            show_levelup_popup(data['level'])

        self.manager.current = "dashboard"

# -------------------------
# Plans Screen
# -------------------------
class PlansScreen(Screen):
    def on_enter(self):
        self.clear_widgets()
        layout = BoxLayout(orientation="vertical", padding=10, spacing=10)

        layout.add_widget(Label(text="📅 Daily & Weekly Plans", font_size=24))

        plans = [
            "Study 2 hours Maths + 1 hour Science",
            "Exercise 1 hour Push-ups + Yoga",
            "Complete Daily Plan = Bonus 20 Points"
        ]
        for p in plans:
            layout.add_widget(Label(text=p))

        layout.add_widget(Button(text="Complete Daily Plan", on_press=self.complete_plan))
        layout.add_widget(Button(text="⬅️ Back to Dashboard", on_press=lambda x: self.manager.current="dashboard"))

        self.add_widget(layout)

    def complete_plan(self, instance):
        data = load_data()
        data['points'] += 20  # bonus points
        old_level = data['level']
        data['level'] = update_level(data['points'])
        save_data(data)
        if old_level != data['level']:
            show_levelup_popup(data['level'])
        popup = Popup(title="Congrats!", content=Label(text="Daily Plan Completed +20 Points"), size_hint=(0.8,0.4))
        popup.open()

# -------------------------
# Summary Screen
# -------------------------
class SummaryScreen(Screen):
    def on_enter(self):
        self.clear_widgets()
        data = load_data()
        layout = BoxLayout(orientation="vertical", padding=10, spacing=10)

        layout.add_widget(Label(text="📊 Weekly & Monthly Summary", font_size=24))
        layout.add_widget(Label(text=f"Total Study Hours: {data['study_hours']}"))
        layout.add_widget(Label(text=f"Total Exercise Hours: {data['exercise_hours']}"))
        layout.add_widget(Label(text=f"Points: {data['points']}"))
        layout.add_widget(Label(text=f"Level: {data['level']}"))
        layout.add_widget(Label(text=f"Daily Streak: {data.get('streak',0)}"))

        # Show daily log
        layout.add_widget(Label(text="📅 Daily Logs:"))
        for day, logs in data['daily_log'].items():
            layout.add_widget(Label(text=f"{day} - Study: {logs['study']} hrs, Exercise: {logs['exercise']} hrs"))

        layout.add_widget(Button(text="⬅️ Back to Dashboard", on_press=lambda x: self.manager.current="dashboard"))

        self.add_widget(layout)

# -------------------------
# App
# -------------------------
class TrackerApp(App):
    def build(self):
        sm = ScreenManager()
        sm.add_widget(DashboardScreen(name="dashboard"))
        sm.add_widget(StudyScreen(name="study"))
        sm.add_widget(ExerciseScreen(name="exercise"))
        sm.add_widget(PlansScreen(name="plans"))
        sm.add_widget(SummaryScreen(name="summary"))
        return sm

if __name__ == "__main__":
    TrackerApp().run()# StudyBodyTracker
Track kRo aur age badhate jao
