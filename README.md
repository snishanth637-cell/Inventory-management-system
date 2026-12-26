#include <stdio.h>
#include <string.h>

#define PRODUCT_FILE "products.dat"
#define TRANS_FILE "transactions.dat"

struct Product {
    int id;
    char name[40];
    int quantity;
    float price;
};

struct StockTransaction {
    int productId;
    char action[10];
    int quantity;
};

void addProduct(void) {
    struct Product p;
    FILE *fp = fopen(PRODUCT_FILE, "ab");

    if (fp == NULL) {
        printf("Unable to open product file.\n");
        return;
    }

    printf("Enter product ID: ");
    scanf("%d", &p.id);

    printf("Enter product name: ");
    scanf("%39s", p.name);

    printf("Enter quantity: ");
    scanf("%d", &p.quantity);

    printf("Enter unit price: ");
    scanf("%f", &p.price);

    if (p.quantity < 0 || p.price < 0) {
        printf("Invalid quantity or price.\n");
        fclose(fp);
        return;
    }

    fwrite(&p, sizeof(struct Product), 1, fp);
    fclose(fp);

    printf("Product saved successfully.\n");
}

void displayProducts(void) {
    struct Product p;
    FILE *fp = fopen(PRODUCT_FILE, "rb");

    if (fp == NULL) {
        printf("No product records found.\n");
        return;
    }

    printf("\nID\tNAME\t\tQTY\tPRICE\n");

    while (fread(&p, sizeof(struct Product), 1, fp) == 1) {
        printf("%d\t%-15s\t%d\t%.2f\n",
               p.id, p.name, p.quantity, p.price);
    }

    fclose(fp);
}

void searchProduct(void) {
    struct Product p;
    int id, found = 0;

    FILE *fp = fopen(PRODUCT_FILE, "rb");

    if (fp == NULL) {
        printf("No product records found.\n");
        return;
    }

    printf("Enter product ID to search: ");
    scanf("%d", &id);

    while (fread(&p, sizeof(struct Product), 1, fp) == 1) {
        if (p.id == id) {
            printf("\nID: %d\nName: %s\nQuantity: %d\nPrice: %.2f\n",
                   p.id, p.name, p.quantity, p.price);
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Product not found.\n");

    fclose(fp);
}

void updateStock(void) {
    struct Product p;
    struct StockTransaction tr;

    FILE *fp = fopen(PRODUCT_FILE, "rb");
    FILE *temp = fopen("temp.dat", "wb");

    int id, amount, found = 0, choice, updated = 0;

    if (fp == NULL || temp == NULL) {
        printf("Unable to open files.\n");
        if (fp != NULL) fclose(fp);
        if (temp != NULL) fclose(temp);
        return;
    }

    printf("Enter product ID: ");
    scanf("%d", &id);

    printf("1. Stock IN  2. Stock OUT: ");
    scanf("%d", &choice);

    printf("Enter quantity: ");
    scanf("%d", &amount);

    while (fread(&p, sizeof(struct Product), 1, fp) == 1) {
        if (p.id == id) {
            found = 1;

            if (amount <= 0) {
                printf("Quantity must be positive.\n");
            }
            else if (choice == 1) {
                p.quantity += amount;
                updated = 1;
            }
            else if (choice == 2 && p.quantity >= amount) {
                p.quantity -= amount;
                updated = 1;
            }
            else {
                printf("Invalid choice or insufficient stock.\n");
            }
        }

        fwrite(&p, sizeof(struct Product), 1, temp);
    }

    fclose(fp);
    fclose(temp);

    if (found) {
        if (updated) {
            remove(PRODUCT_FILE);
            rename("temp.dat", PRODUCT_FILE);

            strcpy(tr.action, choice == 1 ? "IN" : "OUT");
            tr.productId = id;
            tr.quantity = amount;

            FILE *tf = fopen(TRANS_FILE, "ab");

            if (tf != NULL) {
                fwrite(&tr, sizeof(struct StockTransaction), 1, tf);
                fclose(tf);
            }

            printf("Stock updated successfully.\n");
        } else {
            remove("temp.dat");
            printf("Stock was not updated.\n");
        }
    } else {
        remove("temp.dat");
        printf("Product not found.\n");
    }
}

void displayTransactions(void) {
    struct StockTransaction tr;
    FILE *fp = fopen(TRANS_FILE, "rb");

    if (fp == NULL) {
        printf("No transaction records found.\n");
        return;
    }

    printf("\nPRODUCT ID\tACTION\tQUANTITY\n");

    while (fread(&tr, sizeof(struct StockTransaction), 1, fp) == 1) {
        printf("%d\t\t%s\t%d\n",
               tr.productId, tr.action, tr.quantity);
    }

    fclose(fp);
}

int main(void) {
    int choice;

    do {
        printf("\n===== INVENTORY MANAGEMENT SYSTEM =====\n");
        printf("1. Add Product\n");
        printf("2. Display Products\n");
        printf("3. Search Product\n");
        printf("4. Update Stock\n");
        printf("5. Display Transactions\n");
        printf("6. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addProduct();
                break;

            case 2:
                displayProducts();
                break;

            case 3:
                searchProduct();
                break;

            case 4:
                updateStock();
                break;

            case 5:
                displayTransactions();
                break;

            case 6:
                printf("Thank you!\n");
                break;

            default:
                printf("Invalid choice.\n");
        }

    } while (choice != 6);

    return 0;
}
