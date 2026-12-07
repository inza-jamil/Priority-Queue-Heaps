# Priority-Queue-Heaps
Implementation of Priority Queue using Heap (Array-based &amp; Linked List based) and Real-world Application (Hospital System).
# Lab 10: Heap Tree as Priority Queue

## Objective
To understand and implement another important type of Queue, i.e., Priority Queues, using Heap Tree data structures. 

## Activity Outcomes
* Design Priority Queue (Array-based).
* Design Priority Queue (Dynamic / Linked List based).
* Apply Priority Queue in a real-life example (Hospital System).

## Files Included
1. `1_array_based_priority_queue.cpp`: Implements a Priority Queue using an array-based Max Heap.
2. `2_dynamic_priority_queue.cpp`: Implements a Priority Queue using a Dynamic approach (Pointers/Linked List).
3. `3_hospital_priority_queue.cpp`: A real-world simulation of a Hospital System where critical patients get priority.

## Concept
A Priority Queue is a special type of queue where each element has a specific priority. Elements are served based on their priority rather than the First-In-First-Out (FIFO) principle. It is highly efficient when implemented using a Heap Tree.
Lab Task 1
Design a Hospital Registration system for patients using Priority Queue.
a. Assume a struct that you think is appropriate for such a system.
b. Take the priority factor, the condition of patient. 
c. Design it using the above implemented system of Priority Queue.
#include <iostream>
#include <string>
using namespace std;

// Part (a): Struct for Patient
struct Patient {
    string name;
    int age;
    string condition;
    int priority; // Higher number means more critical
};

// Part (b): Function to assign priority based on the patient's condition
int getPriority(string condition) {
    if (condition == "Heart Attack" || condition == "Accident") return 5; // Most Critical
    else if (condition == "High Fever" || condition == "Fracture") return 4;
    else if (condition == "Stomach Pain") return 3;
    else if (condition == "Cold" || condition == "Cough") return 2;
    else return 1; // Normal Checkup
}

// Part (c): Hospital Priority Queue Class (Max Heap based)
class HospitalQueue {
private:
    Patient heap[100]; // Array to store patient records
    int size;

    // Function to swap two patients
    void swap(Patient &a, Patient &b) {
        Patient temp = a;
        a = b;
        b = temp;
    }

    // Maintains heap property while inserting (moves element up)
    void heapifyUp(int index) {
        while (index > 0) {
            int parent = (index - 1) / 2;
            // If parent's priority is less than child's, swap them
            if (heap[parent].priority < heap[index].priority) {
                swap(heap[parent], heap[index]);
                index = parent;
            } else {
                break;
            }
        }
    }

    // Maintains heap property after deletion (moves element down)
    void heapifyDown(int index) {
        int largest = index;
        int left = 2 * index + 1;
        int right = 2 * index + 2;

        // Check if left child has higher priority
        if (left < size && heap[left].priority > heap[largest].priority)
            largest = left;
        // Check if right child has higher priority
        if (right < size && heap[right].priority > heap[largest].priority)
            largest = right;

        // If a child has higher priority, swap and continue down
        if (largest != index) {
            swap(heap[index], heap[largest]);
            heapifyDown(largest);
        }
    }

public:
    // Constructor
    HospitalQueue() { size = 0; }

    // Function to register a new patient
    void registerPatient(string name, int age, string condition) {
        Patient p;
        p.name = name;
        p.age = age;
        p.condition = condition;
        p.priority = getPriority(condition); // Assign priority based on condition

        heap[size] = p;     // Place new patient at the end
        heapifyUp(size);    // Rearrange heap to maintain priority
        size++;
        
        cout << "Registered: " << p.name << " | Condition: " << p.condition 
             << " | Priority: " << p.priority << endl;
    }

    // Function to treat the most critical patient
    void treatPatient() {
        if (size == 0) {
            cout << "No patients waiting in the queue.\n";
            return;
        }
        
        // The root of the heap is the most critical patient
        Patient critical = heap[0]; 
        cout << "\n>>> TREATING PATIENT: " << critical.name 
             << " | Age: " << critical.age 
             << " | Condition: " << critical.condition 
             << " | Priority: " << critical.priority << " <<<\n";

        // Replace root with the last element and reduce size
        heap[0] = heap[size - 1];
        size--;
        heapifyDown(0); // Rearrange heap again
    }

    // Function to display the current waiting list
    void displayQueue() {
        if (size == 0) {
            cout << "Waiting list is empty.\n";
            return;
        }
        cout << "\n--- Current Waiting List (Heap Order) ---\n";
        for (int i = 0; i < size; i++) {
            cout << heap[i].name << " (Priority: " << heap[i].priority 
                 << ", " << heap[i].condition << ")\n";
        }
    }
};

int main() {
    HospitalQueue hospital;
    int choice;

    do {
        cout << "\n===== HOSPITAL REGISTRATION SYSTEM =====\n";
        cout << "1. Register Patient\n";
        cout << "2. Treat Critical Patient\n";
        cout << "3. Display Waiting List\n";
        cout << "4. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;

        switch (choice) {
            case 1: {
                string name, condition;
                int age;
                cout << "Enter Name: "; cin >> name;
                cout << "Enter Age: "; cin >> age;
                cout << "Enter Condition (Heart Attack/Accident/High Fever/Fracture/Stomach Pain/Cold/Cough): ";
                cin.ignore();
                getline(cin, condition);
                hospital.registerPatient(name, age, condition);
                break;
            }
            case 2:
                hospital.treatPatient();
                break;
            case 3:
                hospital.displayQueue();
                break;
            case 4:
                cout << "Exiting system...\n";
                break;
            default:
                cout << "Invalid choice!\n";
        }
    } while (choice != 4);

    return 0;
}
