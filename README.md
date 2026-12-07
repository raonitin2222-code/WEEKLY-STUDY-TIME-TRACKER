# WEEKLY-STUDY-TIME-TRACKER
A Python-based tracker to record study times , set weekly goals , and analyze productivity



import matplotlib.pyplot as plt

# Sample study sessions
sessions = [
    {"day": 1, "subject": "Python", "minutes": 45},
    {"day": 1, "subject": "Maths", "minutes": 60},
    {"day": 2, "subject": "Physics", "minutes": 40},
    {"day": 2, "subject": "Python", "minutes": 50},
    {"day": 3, "subject": "Maths", "minutes": 55},
    {"day": 3, "subject": "Physics", "minutes": 45},
    {"day": 4, "subject": "Python", "minutes": 60},
    {"day": 4, "subject": "Maths", "minutes": 35},
    {"day": 5, "subject": "Physics", "minutes": 50},
    {"day": 5, "subject": "Python", "minutes": 40}
]

days = {
    1: "Monday",
    2: "Tuesday",
    3: "Wednesday",
    4: "Thursday",
    5: "Friday",
    6: "Saturday",
    7: "Sunday"
}


def add_session():
    try:
        day = int(input("Enter day (1-7): "))

        if day not in days:
            print("Invalid day!")
            return

        subject = input("Enter subject: ").strip()

        if not subject:
            print("Subject cannot be empty!")
            return

        minutes = int(input("Enter minutes studied: "))

        if minutes <= 0:
            print("Minutes must be positive!")
            return

        sessions.append({
            "day": day,
            "subject": subject,
            "minutes": minutes
        })

        print("Session added successfully!")

    except ValueError:
        print("Please enter valid numbers!")


def view_sessions():
    print("\n----- SAVED STUDY SESSIONS -----")

    for i, session in enumerate(sessions, start=1):
        print(
            i, days[session["day"]],
            session["subject"],
            str(session["minutes"]) + " minutes"
        )


def show_summary():
    total = sum(s["minutes"] for s in sessions)

    print("\n----- STUDY SUMMARY -----")
    print("Total study time:", total, "minutes")
    print("Total study time:", round(total / 60, 2), "hours")

    subject_time = {}

    for s in sessions:
        subject = s["subject"]
        subject_time[subject] = (
            subject_time.get(subject, 0) + s["minutes"]
        )

    print("\nSubject-wise study time:")

    for subject, minutes in subject_time.items():
        print(subject, ":", minutes, "minutes")


def display_charts():
    subject_time = {}

    for s in sessions:
        subject = s["subject"]
        subject_time[subject] = (
            subject_time.get(subject, 0) + s["minutes"]
        )

    if not subject_time:
        print("No sessions available!")
        return

    plt.figure(figsize=(8, 5))
    plt.bar(subject_time.keys(),
             subject_time.values())
    plt.title("Subject-wise Study Time")
    plt.xlabel("Subjects")
    plt.ylabel("Minutes Studied")

    plt.tight_layout()
    plt.savefig("study_chat.png")
    plt.show(block=False)
    plt.pause(3)
    plt.close()


def main():
    while True:
        print("\n===== WEEKLY STUDY TIME TRACKER =====")
        print("1. Add Session")
        print("2. View Saved Sessions")
        print("3. Show Summary")
        print("4. Display Charts")
        print("5. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_session()

        elif choice == "2":
            view_sessions()

        elif choice == "3":
            show_summary()

        elif choice == "4":
            display_charts()

        elif choice == "5":
            print("Thank you for using Study Time Tracker!")
            break

        else:
            print("Invalid choice! Please try again.")


if __name__ == "__main__":
    main()