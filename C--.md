# Notes

**DISCLAIMER:** These might not be accurate, however I will document what helps me solve as many problems as possible and then edit or adjust anything that turns out to be detrimental later on.

***

### You can cast double values to integer variables when it gets too big and there seems to be no effect?

e.g.
```
    // helper
    double leftover_factorial(int numerator, int denominator)
    {
        double result = 1;
        for (double i = denominator+1; i <= numerator; i++)
            result *= i;
        return result;
    }

    double factorial(int number)
    {
        double result = 1;
        for (double i = 1; i <= number; i++)
            result *= i;
        return result;
    }

    .
    .
    .

    int climbStairs(int n) {

        int total = 0; 

         .
         . 
         .

                total += (leftover_factorial(sequence_length, sequence_length - i))/factorial(i);

         .
         .
         .

        return total; // no conversion needed

    }
};
```