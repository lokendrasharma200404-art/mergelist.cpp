#include<iostream>
using namespace std;

template <typename T>
class Node {
public:
    T data;
    Node* next;

    Node(T data) {
        this->data = data;
        this->next = NULL;
    }
};

// print list
void print(Node<int>* head) {
    while(head != NULL) {
        cout << head->data << " ";
        head = head->next;
    }
    cout << endl;
}

// insert at tail
void insertAtTail(Node<int>* &tail, int d) {
    Node<int>* temp = new Node<int>(d);
    tail->next = temp;
    tail = temp;
}

// merge function (in-place)
void solve(Node<int>* first, Node<int>* second) {

    Node<int>* curr1 = first;
    Node<int>* next1 = curr1->next;

    Node<int>* curr2 = second;
    Node<int>* next2 = NULL;

    while(next1 != NULL && curr2 != NULL) {

        if(curr2->data >= curr1->data && curr2->data <= next1->data) {

            next2 = curr2->next;

            curr1->next = curr2;
            curr2->next = next1;

            curr1 = curr2;
            curr2 = next2;
        }
        else {
            curr1 = next1;
            next1 = next1->next;

            if(next1 == NULL) {
                curr1->next = curr2;
                return;
            }
        }
    }
}

// main merge function
Node<int>* sortTwoLists(Node<int>* first, Node<int>* second) {

    if(first == NULL)
        return second;

    if(second == NULL)
        return first;

    if(first->data <= second->data) {
        solve(first, second);
        return first;
    } else {
        solve(second, first);
        return second;
    }
}

int main() {

    // First list: 1 3 5
    Node<int>* first = new Node<int>(1);
    Node<int>* tail1 = first;
    insertAtTail(tail1, 3);
    insertAtTail(tail1, 5);

    // Second list: 2 4 6
    Node<int>* second = new Node<int>(2);
    Node<int>* tail2 = second;
    insertAtTail(tail2, 4);
    insertAtTail(tail2, 6);

    cout << "First List: ";
    print(first);

    cout << "Second List: ";
    print(second);

    Node<int>* result = sortTwoLists(first, second);

    cout << "Merged List: ";
    print(result);

    return 0;
}