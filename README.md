# Lost-and-Found-System-
Create for Lab Assignment 3 (Data Structure and Algorithm) - Lost and Found System with fully C++ 

#include <iostream>
#include <iomanip>
#include <fstream>
#include <string>
#include <queue>

using namespace std;

const int MAX_CAPACITY = 10000;

class Item {
public:
    int itemID;
    string itemName;
    string category;
    string location;
    string owner;
    int priority;
    string status;

    Item* next;

    Item(int id, string name, string cat, string loc, string own, int prio, string stat)
    {
        itemID = id;
        itemName = name;
        category = cat;
        location = loc;
        owner = own;
        priority = prio;
        status = stat;
        next = NULL;
    }
};

class LostFoundSystem {
private:
    Item* head;
    int totalItems;

    struct ComparePriority {
        bool operator()(Item* a, Item* b) {
            return a->priority < b->priority;
        }
    };

    priority_queue<Item*, vector<Item*>, ComparePriority> priorityItems; queue<int> claimQueue;

public:

    LostFoundSystem() {
        head = NULL;
        totalItems = 0;
    }

    ~LostFoundSystem() {
        saveToFile();
    }

    //----------------------------------
    // Add Item
    //----------------------------------
    void addItem() {

        if(totalItems >= MAX_CAPACITY) {
            cout << "\nStorage Full!\n";
            return;
        }

        int id;
        string name, category, location, owner, status;
        int priority;

        cout << "\nEnter Item ID: ";
        cin >> id;
        cin.ignore();

        cout << "Enter Item Name: ";
        getline(cin, name);

        int categoryChoice;

        cout << "\nSelect Category:\n";
        cout << "1. Electronics\n";
        cout << "2. Personal Items\n";
        cout << "3. Documents\n";
        cout << "4. Bags\n";
        cout << "5. Clothing & Accessories\n";
        cout << "6. Books & Stationery\n";
        cout << "7. University/Office Equipment\n";
        cout << "8. Medical Items\n";
        cout << "9. Others \n";
        cout << "Enter Choice: ";

        cin >> categoryChoice;
        cin.ignore();

        switch(categoryChoice)
        {
            case 1:
                category = "Electronics";
                break;

            case 2:
                category = "Personal Items";
                break;

            case 3:
                category = "Documents";
                break;

            case 4:
                category = "Bags";
                break;

            case 5:
                category = "Clothing & Accessories";
                break;

            case 6:
                category = "Books & Stationery";
                break;

            case 7:
                category = "University/Office Equipment";
                break;
            
            case 8:
                category = "Medical Items";
                break;
            
            case 9:
                category = "Others";
                break;

            default:
                category = "Others";
        }


        cout << "Enter Location Found: ";
        getline(cin, location);

        cout << "Enter Owner Name: ";
        getline(cin, owner);

        cout << "Priority (1-10): ";
        cin >> priority;

        while(priority < 1 || priority > 10) {
            cout << "Invalid. Enter 1-10: ";
            cin >> priority;
        }

        cin.ignore();

        int statusChoice;

        cout << "\nSelect Status:\n";
        cout << "1. Lost\n";
        cout << "2. Found\n";
        cout << "Enter Choice: ";

        cin >> statusChoice;
        cin.ignore();

        status = (statusChoice == 1) ? "Lost" : "Found";

        Item* newItem =
            new Item(id, name, category, location, owner, priority, status);

        if(head == NULL) {
            head = newItem;
        }
        else {
            Item* temp = head;

            while(temp->next != NULL)
                temp = temp->next;

            temp->next = newItem;
        }

        priorityItems.push(newItem);

        totalItems++;

        cout << "\nItem Added Successfully!\n";
    }

    //----------------------------------
    // Display Items
    //----------------------------------
    void displayItems() {

        if(head == NULL) {
            cout << "\nNo records available.\n";
            return;
        }

        Item* temp = head;

        cout << "\n===== LOST & FOUND ITEMS =====\n";

        while(temp != NULL) {

            cout << "\nID: " << temp->itemID;
            cout << "\nName: " << temp->itemName;
            cout << "\nCategory: " << temp->category;
            cout << "\nLocation: " << temp->location;
            cout << "\nOwner: " << temp->owner;
            cout << "\nPriority: " << temp->priority;
            cout << "\nStatus: " << temp->status;
            cout << "\n---------------------------\n";

            temp = temp->next;
        }
    }

    //----------------------------------
    // Search Item
    //----------------------------------
    void searchItem()
    {
        int choice;

        cout << "\n1. Search by Item ID";
        cout << "\n2. Search by Item Name";
        cout << "\nEnter Choice: ";
        cin >> choice;
        cin.ignore(1000, '\n');

        Item* temp = head;
        bool found = false;

        if(choice == 1)
        {
            int searchID;

            cout << "\nEnter Item ID: ";
            cin >> searchID;

            while(temp != NULL)
            {
                if(temp->itemID == searchID)
                {
                    cout << "\nItem Found!";
                    cout << "\nID: " << temp->itemID;
                    cout << "\nName: " << temp->itemName;
                    cout << "\nCategory: " << temp->category;
                    cout << "\nStatus: " << temp->status << endl;

                    found = true;
                    break;
                }

                temp = temp->next;
            }
        }
        else if(choice == 2)
        {
            string searchName;

            cout << "\nEnter Item Name: ";
            getline(cin, searchName);

            while(temp != NULL)
            {
                if(temp->itemName == searchName)
                {
                    cout << "\nItem Found!";
                    cout << "\nID: " << temp->itemID;
                    cout << "\nName: " << temp->itemName;
                    cout << "\nCategory: " << temp->category;
                    cout << "\nStatus: " << temp->status << endl;

                    found = true;
                }

                temp = temp->next;
            }
        }
        else
        {
            cout << "\nInvalid Choice!";
            return;
        }

        if(!found)
        {
            cout << "\nItem Not Found!";
        }
    }
    //----------------------------------
    // Update Item
    //----------------------------------
    void updateItem() {

        int id;

        cout << "\nEnter Item ID: ";
        cin >> id;
        cin.ignore();

        Item* temp = head;

        while(temp != NULL) {

            if(temp->itemID == id) {

                cout << "New Status: ";
                getline(cin, temp->status);

                cout << "\nUpdated Successfully!\n";
                return;
            }

            temp = temp->next;
        }

        cout << "\nItem Not Found!\n";
    }

    //----------------------------------
    // Remove Item
    //----------------------------------
    void removeItem() {

        int id;

        cout << "\nEnter Item ID: ";
        cin >> id;

        Item* temp = head;
        Item* prev = NULL;

        while(temp != NULL) {

            if(temp->itemID == id) {

                if(prev == NULL)
                    head = temp->next;
                else
                    prev->next = temp->next;

                delete temp;

                totalItems--;

                cout << "\nRecord Deleted.\n";
                return;
            }

            prev = temp;
            temp = temp->next;
        }

        cout << "\nItem Not Found.\n";
    }

    //----------------------------------
    // Claim Item (Queue)
    //----------------------------------
    void claimItem() {

        int id;

        cout << "\nEnter Item ID to Claim: ";
        cin >> id;

        claimQueue.push(id);

        cout << "\nClaim Request Added to Queue.\n";
    }

    //----------------------------------
    // Process Claims
    //----------------------------------
    void processClaims() {

        if(claimQueue.empty()) {

            cout << "\nNo Claims Pending.\n";
            return;
        }

        int id = claimQueue.front();
        claimQueue.pop();

        Item* temp = head;

        while(temp != NULL) {

            if(temp->itemID == id) {

                temp->status = "Claimed";

                cout << "\nClaim Processed for "
                     << temp->itemName << endl;

                return;
            }

            temp = temp->next;
        }

        cout << "\nItem Not Found.\n";
    }

    //----------------------------------
    // Show Highest Priority Item
    //----------------------------------
    void showPriorityItem() {

        if(priorityItems.empty()) {

            cout << "\nNo Priority Items.\n";
            return;
        }

        Item* item = priorityItems.top();

        cout << "\nHighest Priority Item\n";
        cout << "ID: " << item->itemID << endl;
        cout << "Name: " << item->itemName << endl;
        cout << "Priority: "
             << item->priority << endl;
    }

    //----------------------------------
    // Save Data
    //----------------------------------
    void saveToFile() {

        ofstream file("LostFoundData.txt");

        file << left
         << setw(10) << "ID"
         << setw(20) << "Name"
         << setw(20) << "Category"
         << setw(20) << "Location"
         << setw(20) << "Owner"
         << setw(15) << "Status"
         << endl;

        file << string(105, '-') << endl;

        Item* temp = head;

        while(temp != NULL)
        {
            file << left
                << setw(10) << temp->itemID
                << setw(20) << temp->itemName
                << setw(20) << temp->category
                << setw(20) << temp->location
                << setw(20) << temp->owner
                << setw(15) << temp->status
                << endl;

            temp = temp->next;
        }

        file.close();
    }
};

int main() {

    LostFoundSystem system;

    int choice;

    do {

        cout << "\n==============================";
        cout << "\n LOST AND FOUND SYSTEM";
        cout << "\n==============================";
        cout << "\n1. Add Item";
        cout << "\n2. Display Items";
        cout << "\n3. Search Item";
        cout << "\n4. Update Item";
        cout << "\n5. Remove Item";
        cout << "\n6. Claim Item";
        cout << "\n7. Process Claims";
        cout << "\n8. Show Highest Priority Item";
        cout << "\n9. Exit";
        cout << "\nEnter Choice: ";

        cin >> choice;

        switch(choice) {

            case 1:
                system.addItem();
                break;

            case 2:
                system.displayItems();
                break;

            case 3:
                system.searchItem();
                break;

            case 4:
                system.updateItem();
                break;

            case 5:
                system.removeItem();
                break;

            case 6:
                system.claimItem();
                break;

            case 7:
                system.processClaims();
                break;

            case 8:
                system.showPriorityItem();
                break;

            case 9:
                cout << "\nSaving Data...\n";
                cout << "Goodbye!\n";
                break;

            default:
                cout << "\nInvalid Choice!\n";
        }

    } while(choice != 9);

    return 0;
}
