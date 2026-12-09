📁 Project Structure - GitHub-la ipdi irukanum:
movie-recommender-c/
├── main.c
├── recommender.h
├── recommender.c
├── README.md
├── Makefile
└── .gitignore
1. File: `main.c`
#include <stdio.h>
#include "recommender.h"

int main() {
    int choice;
    printf("===== MOVIE RECOMMENDER =====\n");
    printf("1. Comedy\n");
    printf("2. Action\n");
    printf("3. Horror\n");
    printf("4. Love / Romance\n");
    printf("5. Thriller\n");
    printf("Enter your choice (1-5): ");
    scanf("%d", &choice);

    recommendMovie(choice);
    printf("\nEnjoy Watching! 🍿\n");
    return 0;
}
2. File: `recommender.h`
#ifndef RECOMMENDER_H
#define RECOMMENDER_H

void recommendMovie(int choice);
void showMovies(char *movies[], int size);

#endif
3. File: `recommender.c`
#include <stdio.h>
#include "recommender.h"

void showMovies(char *movies[], int size) {
    printf("\nTop Picks For You:\n");
    for (int i = 0; i < size; i++) {
        printf("%d. %s\n", i + 1, movies[i]);
    }
}

void recommendMovie(int choice) {
    char *comedy[] = {"Comali", "Doctor", "3 Idiots"};
    char *action[] = {"Vikram", "Jailer", "Leo"};
    char *horror[] = {"Aranmanai", "Pizza", "Demonte Colony"};
    char *love[] = {"96", "Premam", "Sita Ramam"};
    char *thriller[] = {"Ratsasan", "Kaithi", "Vikram Vedha"};

    switch(choice) {
        case 1: showMovies(comedy, 3); break;
        case 2: showMovies(action, 3); break;
        case 3: showMovies(horror, 3); break;
        case 4: showMovies(love, 3); break;
        case 5: showMovies(thriller, 3); break;
        default: printf("Invalid Choice! 1 to 5 kulla kudunga.\n");
    }
}
4. File: `Makefile`
all:
	gcc main.c recommender.c -o movie-recommender
run:
	./movie-recommender
5. File: `.gitignore`
movie-recommender
*.exe
*.o
6. File: `README.md`
🎬 Movie Recommender - C Project

Simple C program that recommends movies based on genre.

How to Run
```bash
gcc main.c recommender.c -o movie-recommender
./movie-recommender
Features
- 5 Genres: Comedy, Action, Horror, Love, Thriller
- Uses Switch Case & Functions
- Clean Modular Code ( .h + .c )

Author
Mohamed Basha

GitHub-la Eppadi Podrathu?
1. GitHub -> **New Repository** -> Peru: `movie-recommender-c`
2. **Upload files** -> mela iruka 6 files-um upload pannu
3. README automatic-a keezha theriyum

Itha zip-a venuma, illa vera movies add panni tharaatta?# movie-Recommended-