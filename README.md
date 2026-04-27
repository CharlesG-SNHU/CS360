Here's a clean README-style write-up that weaves the answers together:

---

**WeightTracker App**

WeightTracker is an Android application designed to help users log their daily weight, set a goal weight, and monitor progress over time. The core user need was simple: a low-friction way to record a number each day and see whether the trend is moving in the right direction, with an optional SMS reminder to stay consistent.

The app required three main screens: a login and registration screen for basic account management, a grid view for browsing weight entries, and an add entry screen for logging new data. The UI was kept deliberately minimal. The grid surfaces the most relevant information without requiring the user to dig for it, and the goal weight input stays visible so progress always has a reference point. Keeping the interface simple was a conscious choice rooted in the idea that a tracking app only works if people actually use it every day.

The development approach centered on keeping the data layer cleanly separated from the UI. SQLite handled persistence through a dedicated database helper class, and the RecyclerView adapter handled display without any direct knowledge of how data was stored. That separation paid off repeatedly when requirements changed, because fixes stayed contained to one layer. It is a strategy worth carrying into any project with a list-based interface.

Testing was done through the Android Emulator across multiple API levels, focusing on the entry and retrieval flow, the login state, and the SMS permission request. This process caught a lifecycle bug where the grid was not refreshing after a new entry was added, which would have been easy to miss without running the full user flow end to end.

The most significant challenge was implementing the SMS notification toggle in a way that handled permission denial gracefully. Android's runtime permission model requires the app to remain functional even when a user declines, so the toggle needed to reflect actual permission state rather than just user preference. Getting that logic right required rethinking how the toggle was initialized on each resume cycle.

The area where the work came together most clearly was the RecyclerView implementation. Managing the adapter, the dataset, and the refresh cycle cleanly while keeping the activity code readable demonstrated a solid grasp of how Android handles dynamic list interfaces.
