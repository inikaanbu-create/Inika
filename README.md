# Inika
Employee_data_cleaning.py,
import pandas as pd

def clean_employee_data(input_file, output_file):
    print("Loading Employee Dataset...")
    df = pd.read_csv(input_file)

    print("\nInitial Data Shape:", df.shape)

    # ----------------------------
    # Handle Missing Values
    # ----------------------------

    # Fill numeric columns with mean
    df["Age"] = df["Age"].fillna(df["Age"].mean())
    df["Salary"] = df["Salary"].fillna(df["Salary"].mean())

    # Fill missing names
    df["Name"] = df["Name"].fillna("Unknown")

    # ----------------------------
    # Standardize Text
    # ----------------------------

    df["Name"] = df["Name"].str.strip().str.title()
    df["Department"] = df["Department"].str.strip().str.title()

    # ----------------------------
    # Convert Data Types
    # ----------------------------

    df["JoinDate"] = pd.to_datetime(df["JoinDate"], errors='coerce')

    # ----------------------------
    # Remove Duplicates
    # ----------------------------

    before = df.shape[0]
    df = df.drop_duplicates()
    after = df.shape[0]

    print(f"Removed {before - after} duplicate rows.")

    # ----------------------------
    # Save Cleaned File
    # ----------------------------

    df.to_csv(output_file, index=False)

    print("\nData Cleaning Completed Successfully!")
    print("Final Data Shape:", df.shape)


if __name__ == "__main__":
    clean_employee_data("employee_data.csv", "cleaned_employee_data.csv")
