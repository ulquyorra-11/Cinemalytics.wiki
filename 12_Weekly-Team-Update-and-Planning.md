## 📅 Entry Date: 2024-02-25

## 📌 Meeting Topic: Working on Data Sets (Separation, Merging and Cleaning)

## ✍️ Author: Uzair

### 🙋 Attendance
- Samer
- Uzair

### ✅ Highlights & Achievements
- Separated netflix, prime, disney+ datasets in movies and series datasets
- Combined movies datasets of all datasets
- Combined series datasets of all datasets
- Removed unnecessary columns director, date_added, show_id, cast, type
- Renamed column listed_in to genre
- Renamed 'duration' to 'duration_min' and 'duration_seasons'
- Replaced empty values with NULL
- Ceated Cleaned dataset files for further use
- Created and assigned new tickets for next tasks


### ❗ Challenges
- DataFrames when saved with Python add a column at the beginning of the dataset. Some data sets were prepared in SQL which did not have this additional column. We discovered this problem while combining the datasets.
- As a solution, we manipulated all the datasets in SQL to avoid using 2 platforms but as a suggestion, only one should be used for the whole process to keep the data uniform.

### 📝 Notes
- Cleaned Data and combined datasets are available in [Cleaned Data sets](https://github.com/ulquyorra-11/OTT_SUGGESTER/tree/main/data/clean) folder.

---
