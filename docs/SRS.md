# Software Requirements Specification (SRS)

## Project Information

**Project Name:** SipBloom

**Version:** 1.0

**Platform:** Windows Desktop

**Programming Language:** Python 3.13+

**IDE:** Visual Studio Code

**GUI Framework:** CustomTkinter

**Developer:** Mokshita Pandit

---

# 1. Introduction

## 1.1 Project Overview

SipBloom is a Windows desktop application that reminds users to drink water while they are studying, coding, or working. The application runs in the background and displays small reminder notifications at regular intervals without interrupting the user's work.

The main goal of SipBloom is to encourage healthy hydration habits through a simple, customizable, and visually pleasant experience.

---

## 1.2 Objectives

The objectives of SipBloom are:

- Help users develop a regular water-drinking habit.
- Display reminders without disturbing the user's workflow.
- Allow users to customize reminders according to their preferences.
- Provide a clean and modern user interface.
- Run efficiently in the background with low resource usage.

---

# 2. Target Users

SipBloom is intended for:

- Students
- Software developers
- Office employees
- Designers
- Remote workers
- Anyone who spends long hours using a computer

---

# 3. Features

## 3.1 Startup

- Start automatically when Windows starts.
- Run in the background.
- Show an icon in the system tray.
- Use minimal system resources.

---

## 3.2 Water Reminder

- Default reminder interval is 45 minutes.
- Users can change the reminder interval.
- Reminder notifications disappear automatically after 15 seconds.
- Notifications do not require any user interaction.

---

## 3.3 Notifications

- Display at the bottom-right corner of the screen.
- Smooth slide-in animation.
- Fade out automatically.
- Rounded corners.
- Optional notification sounds.

---

## 3.4 Quotes

SipBloom displays different types of quotes.

Categories include:

- Sweet and Caring
- Study
- Coding
- Motivation
- Self Care
- Funny
- Playful
- Morning
- Night

Quote Distribution:

- 80% English
- 20% Gujarati-English mix

Rules:

- No consecutive repeated quotes.
- Random selection with balanced variety.
- Quotes should remain suitable for college, office, and professional environments.

---

## 3.5 Mascots

Users can select or randomly display different mascots.

Available mascots include:

- Cat
- Puppy
- Bunny
- Panda
- Bear
- Fox
- Koala
- Penguin
- Duck
- Otter
- Sloth
- Frog
- Hedgehog
- Squirrel
- Deer
- Cow
- Tiger Cub
- Lion Cub
- Chick
- Raccoon

The application avoids showing the same mascot repeatedly.

---

## 3.6 Themes

Built-in themes:

- Sakura
- Ocean
- Midnight
- Clouds
- Matcha
- Lavender
- Sunset
- Winter

Users can select a fixed theme or allow random themes.

---

## 3.7 Pause Options

Users can pause reminders for:

- 30 minutes
- 1 hour
- 2 hours
- Until a selected date and time

Users can resume reminders at any time.

---

## 3.8 Exam Mode

Users can schedule exam periods.

During the scheduled period:

- Reminders are paused automatically.
- Reminders resume automatically after the schedule ends.

---

## 3.9 Focus Mode

SipBloom pauses reminders automatically while the user is:

- Giving PowerPoint presentations
- Attending Zoom meetings
- Attending Google Meet meetings
- Using Microsoft Teams
- Watching full-screen videos
- Playing games

After the activity ends, reminders continue normally.

---

## 3.10 Sleep Detection

When the laptop wakes from sleep:

- SipBloom displays a welcome back message.
- Missed reminders are ignored.
- The next reminder starts from the normal interval.

---

## 3.11 Virtual Plant

Users can choose one virtual plant.

Available plants:

- Cherry Blossom
- Sunflower
- Cactus
- Clover
- Indoor Plant

The plant grows gradually over time based on continued use of the application.

---

## 3.12 Settings

Users can customize:

- Reminder interval
- Daily water goal
- Theme
- Mascot
- Notification sound
- Startup with Windows
- Transparency
- Font size
- Notification position
- Language

---

# 4. Non-Functional Requirements

## Performance

- Fast startup.
- Low CPU usage.
- Low memory usage.
- Smooth animations.

## Reliability

- Save user settings automatically.
- Restore settings after restarting the application.
- Continue reminders without data loss.

## Usability

- Simple interface.
- Easy to configure.
- Consistent design.
- Suitable for beginners.

## Security

- Store all user data locally.
- No internet connection required.
- No personal data collection.

---

# 5. Technology Stack

| Component | Technology |
|-----------|------------|
| Programming Language | Python 3.13+ |
| GUI | CustomTkinter |
| Image Processing | Pillow |
| System Tray | pystray |
| Notifications | Windows Toast Notifications |
| Data Storage | JSON |
| Packaging | PyInstaller |
| Version Control | Git & GitHub |

---

# 6. Future Enhancements

Possible future improvements include:

- Cloud synchronization
- Android companion application
- Smartwatch notifications
- AI-generated quotes
- Weather-based hydration suggestions

---

# 7. Conclusion

SipBloom aims to provide a simple, attractive, and customizable hydration reminder experience. By combining reminders with themes, mascots, motivational quotes, and smart scheduling, the application encourages users to maintain healthy hydration habits while minimizing interruptions during daily work.