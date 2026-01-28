# Book-App
simple C console application for a Book App (Book Management System).
#include <stdio.h>
#include <string.h>

struct Book {
    int id;
    char title[50];
    char author[50];
    float price;
};

int main() {
    struct Book books[100];
    int choice, count = 0, searchId, found;

    do {
        printf("\n--- Book App Menu ---\n");
        printf("1. Add Book\n");
        printf("2. Display All Books\n");
        printf("3. Search Book by ID\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("\nEnter Book ID: ");
                scanf("%d", &books[count].id);

                printf("Enter Book Title: ");
                scanf(" %[^\n]", books[count].title);

                printf("Enter Author Name: ");
                scanf(" %[^\n]", books[count].author);

                printf("Enter Price: ");
                scanf("%f", &books[count].price);

                count++;
                printf("Book added successfully!\n");
                break;

            case 2:
                printf("\n--- Book List ---\n");
                for (int i = 0; i < count; i++) {
                    printf("\nBook ID: %d", books[i].id);
                    printf("\nTitle: %s", books[i].title);
                    printf("\nAuthor: %s", books[i].author);
                    printf("\nPrice: %.2f\n", books[i].price);
                }
                break;

            case 3:
                printf("\nEnter Book ID to search: ");
                scanf("%d", &searchId);
                found = 0;

                for (int i = 0; i < count; i++) {
                    if (books[i].id == searchId) {
                        printf("\nBook Found!");
                        printf("\nTitle: %s", books[i].title);
                        printf("\nAuthor: %s", books[i].author);
                        printf("\nPrice: %.2f\n", books[i].price);
                        found = 1;
                        break;
                    }
                }

                if (!found) {
                    printf("Book not found.\n");
                }
                break;

            case 4:
                printf("Exiting Book App...\n");
                break;

            default:
                printf("Invalid choice! Try again.\n");
        }

    } while (choice != 4);

    return 0;
}

