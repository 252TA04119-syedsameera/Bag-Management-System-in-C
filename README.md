#include <stdio.h>

struct Bag
{
    int id;
    char name[30];
    char type[30];
    char material[30];
    float price;
    int quantity;
};

void addBag(struct Bag b[], int *n)
{
    printf("\nEnter Bag ID: ");
    scanf("%d", &b[*n].id);

    printf("Enter Bag Name: ");
    scanf(" %[^\n]", b[*n].name);

    printf("Enter Bag Type: ");
    scanf(" %[^\n]", b[*n].type);

    printf("Enter Material: ");
    scanf(" %[^\n]", b[*n].material);

    printf("Enter Price: ");
    scanf("%f", &b[*n].price);

    printf("Enter Quantity: ");
    scanf("%d", &b[*n].quantity);

    (*n)++;

    printf("\nBag added successfully!\n");
}

void displayBags(struct Bag b[], int n)
{
    int i;

    if (n == 0)
    {
        printf("\nNo bag records available.\n");
        return;
    }

    printf("\n========== BAG DETAILS ==========\n");

    for (i = 0; i < n; i++)
    {
        printf("\nBag %d\n", i + 1);
        printf("ID       : %d\n", b[i].id);
        printf("Name     : %s\n", b[i].name);
        printf("Type     : %s\n", b[i].type);
        printf("Material : %s\n", b[i].material);
        printf("Price    : Rs. %.2f\n", b[i].price);
        printf("Quantity : %d\n", b[i].quantity);
    }
}

void searchBag(struct Bag b[], int n)
{
    int id, i, found = 0;

    printf("\nEnter Bag ID to search: ");
    scanf("%d", &id);

    for (i = 0; i < n; i++)
    {
        if (b[i].id == id)
        {
            printf("\nBag Found!\n");
            printf("ID       : %d\n", b[i].id);
            printf("Name     : %s\n", b[i].name);
            printf("Type     : %s\n", b[i].type);
            printf("Material : %s\n", b[i].material);
            printf("Price    : Rs. %.2f\n", b[i].price);
            printf("Quantity : %d\n", b[i].quantity);

            found = 1;
            break;
        }
    }

    if (found == 0)
        printf("\nBag not found.\n");
}

void calculateTotal(struct Bag b[], int n)
{
    int i;
    float total = 0;

    for (i = 0; i < n; i++)
    {
        total += b[i].price * b[i].quantity;
    }

    printf("\nTotal value of all bags = Rs. %.2f\n", total);
}

int main()
{
    struct Bag b[100];
    int n = 0;
    int choice;

    do
    {
        printf("\n\n================================");
        printf("\n        BAG MANAGEMENT SYSTEM");
        printf("\n================================");

        printf("\n1. Add Bag");
        printf("\n2. Display Bags");
        printf("\n3. Search Bag");
        printf("\n4. Calculate Total Value");
        printf("\n5. Exit");

        printf("\n\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                addBag(b, &n);
                break;

            case 2:
                displayBags(b, n);
                break;

            case 3:
                searchBag(b, n);
                break;

            case 4:
                calculateTotal(b, n);
                break;

            case 5:
                printf("\nThank you!\n");
                break;

            default:
                printf("\nInvalid choice! Try again.\n");
        }

    } while (choice != 5);

    return 0;
}
