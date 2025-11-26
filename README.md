
    #include <stdio.h>

    int main() {
    FILE *fp;      
    int choice;
    char filename[30];
    char data[200];

    do {
        printf("\n===== BASIC FILE OPERATIONS =====\n");
        printf("1. Write to a File\n");
        printf("2. Read a File\n");
        printf("3. Display File Contents\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        getchar(); 

        switch (choice) {

        case 1: 
            printf("Enter file name: ");
            scanf("%s", filename);
            getchar();

            fp = fopen(filename, "w");
            if (fp == NULL) {
                printf("Error: Could not open file for writing.\n");
                break;
            }

            printf("Enter data to write: ");
            fgets(data, sizeof(data), stdin);

            fprintf(fp, "%s", data);
            printf("Data written successfully.\n");

            fclose(fp);
            break;

        case 2:  
            printf("Enter file name: ");
            scanf("%s", filename);

            fp = fopen(filename, "r");
            if (fp == NULL) {
                printf("Error: File not found or permission denied.\n");
                break;
            }

            fscanf(fp, "%s", data);
            printf("Data read from file: %s\n", data);

            fclose(fp);
            break;

        case 3:  
            printf("Enter file name: ");
            scanf("%s", filename);

            fp = fopen(filename, "r");
            if (fp == NULL) {
                printf("Error: Unable to open file.\n");
                break;
            }

            printf("\n----- FILE CONTENTS -----\n");
            char ch;
            while ((ch = fgetc(fp)) != EOF) {
                putchar(ch);
            }
            printf("\n-------------------------\n");

            fclose(fp);
            break;

        case 4:
            printf("Exiting program...\n");
            break;

        default:
            printf("Invalid choice. Please try again.\n");
        }

    } while (choice != 4);

    return 0;
    }
