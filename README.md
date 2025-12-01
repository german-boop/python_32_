# python_32_
python_32_


# Simple Colorful Fractal Example: Sierpinski Triangle

import turtle  # For drawing
import random  # For random colors

# Function to draw a triangle fractal with colors
def sierpinski(length, depth):
    if depth == 0:
        turtle.fillcolor(random.choice(colors))  # Pick a random color
        turtle.begin_fill()
        for _ in range(3):
            turtle.forward(length)
            turtle.left(120)
        turtle.end_fill()
    else:
        sierpinski(length / 2, depth - 1)
        turtle.forward(length / 2)
        sierpinski(length / 2, depth - 1)
        turtle.backward(length / 2)
        turtle.left(60)
        turtle.forward(length / 2)
        turtle.right(60)
        sierpinski(length / 2, depth - 1)
        turtle.left(60)
        turtle.backward(length / 2)
        turtle.right(60)

# Setup turtle
turtle.speed(0)
turtle.penup()
turtle.goto(-200, -150)
turtle.pendown()

# Define some colors
colors = ["red", "yellow", "blue", "green", "orange", "purple", "pink"]

# Draw fractal
sierpinski(400, 3)  # length=400, depth=3

# Finish
turtle.done()

