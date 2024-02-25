## 📅 Entry Date: 2024-02-25

## 📌 Meeting Topic: Working on Data Sets (Separation, merging and Cleaning)

## ✍️ Author: Uzair

### 🙋 Attendance
- Samer
- Uzair

### ✅ Highlights & Achievements
- Separated netflix, prime, disney+ datasets in movies and series datasets
- Combined movies datasets of all datasets
- Combined series datasets of all datasets
- Removed unncessary columns director, date_added, show_id, cast, type
- Renamed column listed_in to gene
- Renmed duration to duration_min
- Replaced empty values with NULL
- 

### ❗ Challenges
- DataFrames when saved with Python add a column at the beginning of the dataset. Some data sets were prepared in SQL which did not have this additional column. We discovered this problem while combining the datasets.
- As a solution, we manipulated the datasets in SQL to avoid using 2 platforms but as a suggestion, only one should be used for the whole process to keep the data uniform.

### 📝 Notes
- [Any additional notes, reflections, or observations. This could include insights for future meetings, ideas for overcoming challenges, or other relevant information.]

---
