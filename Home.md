Welcome to the Functional-Programming wiki!

# First-Class and Higher-Order Functions
     ###	Pure Functions


      # Function Storage
      function_storage = {}

      # Storing Functions
      def store_function(key, func):
           function_storage[key] = func

      # Retrieving Functions
      def get_function(key):
              return function_storage.get(key)

      # Higher-Order Function: Applying a function to a list
      def apply_function_to_list(func, data):
           return [func(item) for item in data]

      # Pure Function: Calculate square of a number
      def calculate_square(num):
          return num * num

      # Lambda Function: Applying a simple transformation
      add_two = lambda x: x + 2

      # Example usage:
      if __name__ == "__main__":
          # Store functions
          store_function('square', calculate_square) # Function of calculate_square will be run using the name square after this line
          store_function('add_two', add_two)

          # Retrieve and use functions
          square_func = get_function('square') # calculate_square is stored as square 3 lines above
          add_two_func = get_function('add_two')

    print("Square of 5:", square_func(5))
    print("Add two to 10:", add_two_func(10))

    # Higher-order function usage
    data = [1, 2, 3, 4, 5]
    print("Applying square function to data:", apply_function_to_list(square_func, data))

    # Using lambda function
    print("Adding two to 7 (using lambda):", add_two(7))

<img width="1050" alt="Screen Shot 2024-01-13 at 6 48 19 PM" src="https://github.com/mousavibehnam85/Functional-Programming/assets/154640858/f593c205-6ec5-4714-b331-3020a2b7ff3d">


# Map, Filter, and Reduce
      ###	List Comprehensions and Generator Expressions
      ### Lambda Function

      from functools import reduce

      # Example data
      data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

      # Using map to square each element
      squared = list(map(lambda x: x * x, data)) #The map() function applies a given function to each item in an iterable

      # Using filter to get even numbers
      even_numbers = list(filter(lambda x: x % 2 == 0, data))

      # Using reduce to find the sum of elements
      sum_of_elements = reduce(lambda x, y: x + y, data)

      # List comprehension to create squares of even numbers
      squares_of_even = [x * x for x in data if x % 2 == 0]

      # Generator expression for generating squares of numbers
      generator_squares = (x * x for x in data)

      # Example usage:
      if __name__ == "__main__":
          print("Squared using map:", squared)
          print("Even numbers using filter:", even_numbers)
          print("Sum of elements using reduce:", sum_of_elements)
          print("Squares of even numbers using list comprehension:", squares_of_even)

          print("Generator expression for squares:")
        
       for square in generator_squares: # What ever other name you choose instead it still will be the formula related squaring of numbers
             print(square)

          print("Generator expression for squares:",generator_squares)

<img width="1000" alt="Screen Shot 2024-01-13 at 6 55 36 PM" src="https://github.com/mousavibehnam85/Functional-Programming/assets/154640858/ac3ae31a-6934-44ac-ab01-7aef154aa3f0">

