#include <iostream>
#include <string>
using namespace std;

// Student Structure
struct Student {
    int id;
    string name;
    string course;
    string department;
};

int main() {

    Student students[100];
    int totalStudents = 0;
    int choice;

    do {

        cout << "\n========== STUDENT MANAGEMENT SYSTEM ==========\n";
        cout << "1. Add Student\n";
        cout << "2. Display Students\n";
        cout << "3. Search Student\n";
        cout << "4. Update Student\n";
        cout << "5. Delete Student\n";
        cout << "6. Exit\n";
        cout << "Enter Your Choice: ";
        cin >> choice;

        // ADD STUDENT
        if(choice == 1) {

            cout << "\nEnter Student ID: ";
            cin >> students[totalStudents].id;

            cin.ignore();

            cout << "Enter Student Name: ";
            getline(cin, students[totalStudents].name);

            cout << "Enter Course: ";
            getline(cin, students[totalStudents].course);

            cout << "Enter Department: ";
            getline(cin, students[totalStudents].department);

            totalStudents++;

            cout << "\nStudent Added Successfully!\n";
        }

        // DISPLAY STUDENTS
        else if(choice == 2) {

            if(totalStudents == 0) {
                cout << "\nNo Student Record Found!\n";
            }

            else {

                cout << "\n========== STUDENT LIST ==========\n";

                for(int i = 0; i < totalStudents; i++) {

                    cout << "\nStudent " << i + 1 << endl;

                    cout << "ID         : " 
                         << students[i].id << endl;

                    cout << "Name       : " 
                         << students[i].name << endl;

                    cout << "Course     : " 
                         << students[i].course << endl;

                    cout << "Department : " 
                         << students[i].department << endl;
                }
            }
        }

        // SEARCH STUDENT
        else if(choice == 3) {

            int searchId;
            bool found = false;

            cout << "\nEnter Student ID to Search: ";
            cin >> searchId;

            for(int i = 0; i < totalStudents; i++) {

                if(students[i].id == searchId) {

                    cout << "\nStudent Found Successfully!\n";

                    cout << "ID         : " 
                         << students[i].id << endl;

                    cout << "Name       : " 
                         << students[i].name << endl;

                    cout << "Course     : " 
                         << students[i].course << endl;

                    cout << "Department : " 
                         << students[i].department << endl;

                    found = true;
                    break;
                }
            }

            if(found == false) {
                cout << "\nStudent Not Found!\n";
            }
        }

        // UPDATE STUDENT
        else if(choice == 4) {

            int updateId;
            bool found = false;

            cout << "\nEnter Student ID to Update: ";
            cin >> updateId;

            for(int i = 0; i < totalStudents; i++) {

                if(students[i].id == updateId) {

                    cin.ignore();

                    cout << "Enter New Name: ";
                    getline(cin, students[i].name);

                    cout << "Enter New Course: ";
                    getline(cin, students[i].course);

                    cout << "Enter New Department: ";
                    getline(cin, students[i].department);

                    cout << "\nStudent Updated Successfully!\n";

                    found = true;
                    break;
                }
            }

            if(found == false) {
                cout << "\nStudent Not Found!\n";
            }
        }

        // DELETE STUDENT
        else if(choice == 5) {

            int deleteId;
            bool found = false;
cout << "\nEnter Student ID to Delete: ";
            cin >> deleteId;

            for(int i = 0; i < totalStudents; i++) {

                if(students[i].id == deleteId) {

                    for(int j = i; j < totalStudents - 1; j++) {

                        students[j] = students[j + 1];
                    }

                    totalStudents--;

                    cout << "\nStudent Deleted Successfully!\n";

                    found = true;
                    break;
                }

           }

            if(found == false) {
                cout << "\nStudent Not Found!\n";
            }
        }

        // EXIT
        else if(choice == 6) {

            cout << "\nProgram Closed Successfully!\n";
        }

        // INVALID CHOICE
        else {

            cout << "\nInvalid Choice! Please Try Again.\n";
        }

    } while(choice != 6);

    return 0;
}
