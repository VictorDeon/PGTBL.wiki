# Exemplo das técnicas especificadas

* [Arquivo principal](#main)
* [Arquivo de exceções](#validations)
* [Arquivo Erastotenes que o cliente terá acesso](#generator)
* [Arquivo com a parte lógica do Erastotenes](#calculator)
* [Arquivo com os testes unitários](#tests)

<a name="main"></a>
## Arquivo principal: main.py

```py
"""
Main file to execute Eratostenes algorithm
"""

from eratostenes.prime_numbers_generator import PrimeNumbersGenerator


def main():
    """
    Client funcionality
    """

    generator = PrimeNumbersGenerator()

    max_number = int(input("Insert the prime max number: "))

    print(generator.generate_prime_numbers_to(max_number))

if __name__ == '__main__':
    main()
```

<a name="validations"></a>
## Arquivo de exceções: validations_exception.py

```py
"""
This file has exceptions about invalid inserted numbers
"""

class InvalidInsertedNumberException(Exception):
    """
    Thrown an exception if the inserted number is a integer and greater than 2
    """

    def __init__(self):
        Exception.__init__(self, "Inserted number must be integer and greater than 2")
```

<a name="generator"></a>
## Arquivo principal do Erastotenes que o cliente terá acesso: prime_numbers_generator.py

```py
from eratostenes.prime_numbers_calculator import PrimeNumbersCalculator


class PrimeNumbersGenerator(object):
    """
    Prime numbers generator using Eratostenes algorithm.
    """

    def generate_prime_numbers_to(self, number_inserted):
        """
        Generates prime numbers to 'n' using Eratostenes algorithm.

        Parameters:

            @param number_inserted: Generate prime numbers from 2 to inserted number
            @type max_number: Integer

        Return:

            @return: String with generated prime numbers.
            @rtype: String

        Exception:

            @raise: Invalid max number exception if the max number is less than 2

        Example:

            >>> max_number = 7
            >>> generate_prime_numbers_to(max_number)
            "2, 3, 5, 7"

        """

        prime_numbers_calculator = PrimeNumbersCalculator(number_inserted)
        return prime_numbers_calculator.calculate()
```

<a name="calculator"></a>
## Arquivo com a parte lógica do Erastotenes: prime_numbers_calculator.py

```py
from eratostenes.validations_exception import InvalidInsertedNumberException


class PrimeNumbersCalculator(object):
    """
    Prime numbers generator using Eratostenes algorithm.
    Take a number and marks its multiples.
    The remaining numbers are prime numbers.
    Example:
        2 to 22 is True
        2*2 to 22 = 4(False), 6(False), 8(False), 10(False), 12(False), ...
        2*3 to 22 = 6(False), 9(False), 12(False), ...
        2*5 to 22 = 10(False), 15(False), 20(False)
        Return: 2, 3, 5, ...
    """

    SMALLEST_PRIME = 2

    def __init__(self, inserted_number):
        self.inserted_number = inserted_number
        self.prime_list = self.__initializes_prime_list()

    def calculate(self):
        # get the list of prime numbers or an invalidMaxNumber exception

        if (self.inserted_number >= self.SMALLEST_PRIME):
            return self.__get_prime_numbers()
        else:
            raise InvalidInsertedNumberException()

    def __get_prime_numbers(self):
        # Generates prime numbers to n using Eratostenes algorithm.

        potential_prime_numbers = range(self.SMALLEST_PRIME, self.inserted_number + 1)

        for number in potential_prime_numbers:
            self.__verify_if_is_prime(number)

        return self.__format_string_result()

    def __verify_if_is_prime(self, number):
        # Verify if the potential prime number is prime

        is_prime = self.prime_list[number]

        if (is_prime):
            self.__insert_false_on_multiples_prime(number)

    def __insert_false_on_multiples_prime(self, number):
        # When get the prime number insert false on their multiple

        multiple_number = self.SMALLEST_PRIME * number
        increment_number = number
        multiple_numbers = range(multiple_number, self.inserted_number + 1, increment_number)

        for number in multiple_numbers:
            self.prime_list[number] = False

    def __format_string_result(self):
        # Insert all prime numbers until inserted number on string result with format "2, 3, 5, ..."

        COMMA = ', '
        string_result = str(self.SMALLEST_PRIME)
        prime_numbers = range(self.SMALLEST_PRIME + 1, self.inserted_number + 1)

        for number in prime_numbers:
            is_prime = self.prime_list[number]

            if (is_prime):
                string_result += COMMA + str(number)

        return string_result

    def __initializes_prime_list(self):
        # Initializes the array with True on all potential prime numbers that going from 2 until inserted number

        potential_prime_list = []

        potential_prime_list.append(False)
        potential_prime_list.append(False)

        number = int(self.SMALLEST_PRIME)

        while (number <= self.inserted_number):
            potential_prime_list.append(True)
            number += 1

        return potential_prime_list
```

<a name="tests"></a>
## Testes do sistema: /tests/test_prime_number_generator.py

```py
"""
Test the PrimeNumbersGenerator class using pytest
"""

from eratostenes.prime_numbers_generator import PrimeNumbersGenerator
from eratostenes.validations_exception import InvalidInsertedNumberException


class TestPrimeNumberGenerator(object):
    """
    Unit test cases to test the PrimeNumbersGenerator class
    """

    prime_generator = PrimeNumbersGenerator()

    def test_prime_numbers_to_two(self):
        """
        Test the first prime number
        """

        self.__verify_generate_prime_numbers("2", 2)

    def test_prime_numbers_to_three(self):
        """
        Test two prime numbers
        """

        self.__verify_generate_prime_numbers("2, 3", 3)

    def test_prime_numbers_to_four(self):
        """
        Test two prime numbers
        """

        self.__verify_generate_prime_numbers("2, 3", 4)

    def test_prime_numbers_to_five(self):
        """
        Test three prime numbers
        """

        self.__verify_generate_prime_numbers("2, 3, 5", 5)

    def test_prime_numbers_to_ten(self):
        """
        Test four prime numbers
        """

        self.__verify_generate_prime_numbers("2, 3, 5, 7", 10)

    def test_prime_numbers_to_twenty_two(self):
        """
        Test eight prime numbers
        """

        self.__verify_generate_prime_numbers("2, 3, 5, 7, 11, 13, 17, 19", 22)

    def test_inserted_number_one(self):
        """
        Test invalid max number: 1
        """

        self.__verify_invalid_inserted_number_rejected(1)

    def test_inserted_number_zero(self):
        """
        Test invalid max number: 0
        """

        self.__verify_invalid_inserted_number_rejected(0)

    def test_inserted_number_negative(self):
        """
        Test invalid max number: -1
        """

        self.__verify_invalid_inserted_number_rejected(-1)

    def __verify_invalid_inserted_number_rejected(self, inserted_number):
        # Verifies if the exception is throw for an invalid inserted number.

        try:
            self.prime_generator.generate_prime_numbers_to(inserted_number)
        except InvalidInsertedNumberException:
            assert True is True

    def __verify_generate_prime_numbers(self, expected_list, inserted_number):
        # Verifies if the returned prime string matches the expected string

        returned_list = self.prime_generator.generate_prime_numbers_to(inserted_number)
        assert expected_list == returned_list
```