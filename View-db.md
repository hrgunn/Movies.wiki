from controller import Controller

class View_
def __init__(self):
	pass

	def how_many(self):
		how_many = input(Do you know exactly what you are looking to find?).lower()
		while how_many != "yes" and how_many != "no":
			how_many = input("Im sorry, your input does not match either of the answer choices, please type 'yes' or 'no'")
			return how_many

	def movie_search(self):
		movie = input(
			"""
			What movie would you like to search for?
			""")
		return movie

	def movie_display(self, title, year,director, cast, plot):
		print("""
			Title : {title}
			Year : {year}
			Director : {director}
			Cast : {cast}
			Plot : {plot})
			""".format(title = title, year = year, director=director, cast = cast, plot = plot)

	def movie_select_display(self, movies):
		print("Please type in a movie title from the list below!:")
		for i in movies:
			print("{movies}").format(movies = i))

	def search_again(self):
		repeat = input("Do you really need another search? Go outside man it's nice out.").lower()
		return again

	def no_more(self):
		print("We didn't want you to do it again either, get out!")
