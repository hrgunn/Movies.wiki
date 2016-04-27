Welcome to the Movies wiki!
from model_OMDB import Model
from view import View

class Controller:
	def __init__(self):
		self.model = Model()
		self.view = View()

	def search(self):
		self.how_many()
		self.new_search

	def how_many(self):
		how_many = self.view.how_many()
		if how_many == "yes":
			self.search_title()
		elif how_many == "no":
			self.search_movie()
			self.search_title()
		else:
			return print("how_many does not like your input, jerk") 
#this part will look at multiple movies at a time.
	def search_movie(self):
		movie = self.view_search()
		value = self.model.fetch_movie_title(movie)
		return self.print_movies_list(value)
# this part will only look for one movie at a time.
	def search_specific(self):
		movie = self.view.movie_search()
		value = self.model.fetch_movie_title(movie)
		return value

	def print_specific_list(self, movie):
		self.view.movie_display(movie[0], movie[1], movie[2], movie[3], movie[4])

	def print_many_list(self):
		show = self.movie_list_display(movies)
		return show

	def new_search(self):
		again = self.view.search_against()
		if again == "yes":
			self.search()
		if again == "no":
			self.view.no_more()
			return False
		else:
			self.new_search()

now = Search()

now.search()