# Animal-Safety-Monitoring-System
This project helps monitor and protect animals in a wildlife reserve or zoo.
#include <stdio.h>
#include <string.h>

struct Animal {
    int id;
    char name[30];
    char location[20];
    char health[20];
};

int main() {
    struct Animal animals[5];
    int n, i;
    
    printf("---- ANIMAL SAFETY MONITORING SYSTEM ----\n");
    printf("Enter number of animals to monitor: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("\nEnter details for Animal %d\n", i + 1);
        printf("ID: ");
        scanf("%d", &animals[i].id);
        printf("Name: ");
        scanf("%s", animals[i].name);
        printf("Location (Safe/Danger): ");
        scanf("%s", animals[i].location);
        printf("Health Status (Normal/Critical): ");
        scanf("%s", animals[i].health);
    }

    printf("\n---- MONITORING REPORT ----\n");
    for (i = 0; i < n; i++) {
        printf("\nAnimal ID: %d\n", animals[i].id);
        printf("Name: %s\n", animals[i].name);
        printf("Location: %s\n", animals[i].location);
        printf("Health: %s\n", animals[i].health);

        if (strcmp(animals[i].location, "Danger") == 0 || strcmp(animals[i].health, "Critical") == 0) {
            printf("⚠️ ALERT: %s needs immediate attention!\n", animals[i].name);
        } else {
            printf("✅ %s is safe and healthy.\n", animals[i].name);
        }
    }

    printf("\nMonitoring Complete. System Active.\n");
    return 0;
}
