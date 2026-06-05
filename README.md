# Movie-Collection-Using-Python

MENU_PROMPT = "\n Enter 'a' to add a movie, 'l' to show movies, 'f' to find movies, or 'q' to quit:"
movies = []  #movies dictionaries

#Now we are going to add movie function
def add_movie():
    title = input("Enter the movie title: ")
    director = input("Enter the director: ")
    year = input("Enter the movie released year: ")

    movies.append({  #adding the input given by the user to the movie dictionary
        'title': title,
        'director': director,
        'year': year
    })

#Now we are going to show movie funtion
def show_movies():
    for movie in movies:
        print_movie(movie)

#Now we are going to add print movie funtion
def print_movie(movie):
    print(f"Title: {movie['title']}")
    print(f"Director: {movie['director']}")
    print(f"Released Year: {movie['year']}")

#Now we are going to add find movies function
def find_movies():
    search_title = input("Enter the movie title you are looking for: ")
    for movie in movies:
        if movie["title"] == search_title:
            print_movie(movie)

#Now we are going to create menu function
def menu():
    selection = input(MENU_PROMPT)
    while selection != "q":
        if selection == "a":
            add_movie()
        elif selection == "l":
            show_movies()
        elif selection == "f":
            find_movies()
        elif selection == "q":
            break
        else:
            print("Unknown command. Please try again.")

        selection = input(MENU_PROMPT)

menu()
