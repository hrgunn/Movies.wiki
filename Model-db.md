from controller import Controller
from view import View

class Model:
	def __init__(self):
		pass

	def fetch_list_movies(self, movie):
		movie_endpoint = ("http://www.omdbapi.com/?t={a}".format(a=movie)).json()
		 movies = requests.get("http://www.omdbapi.com/?s={a}".format(a=movie)).json()
		 query = [i["Title"] for i in movies_list]


 def fetch_movie_title(self, movie):
	movie = requests.get("http://www.omdbapi.com/?t={a}".format(a=movie)).json()
	movie_details = [movie['Title'], movie['Year'], movie['Title'], movie['Actors'], movie['Plot']]
	return movie_details