import turtle
import math
import colorsys

# Setup screen
screen = turtle.Screen()
screen.title("Open Geometric Starburst Pattern")
screen.bgcolor("black")
screen.colormode(255)

# Create turtle
t = turtle.Turtle()
t.speed(0)
t.hideturtle()
t.pensize(2)

# Parameters
n_sides = 12           # Number of points on each polygon (like a dodecagon)
layers = 3             # Number of concentric polygons
base_radius = 100      # Radius of innermost polygon
radius_step = 80       # Distance between polygon layers

# Convert HSV to RGB (0-255)
def hsv_to_rgb(h, s, v):
  r, g, b = colorsys.hsv_to_rgb(h, s, v)
  return int(r*255), int(g*255), int(b*255)

# Generate points of a regular polygon
def polygon_points(n, radius):
  points = []
  for i in range(n):
      angle = 2 * math.pi * i / n - math.pi / 2  # start at top
      x = radius * math.cos(angle)
      y = radius * math.sin(angle)
      points.append((x, y))
  return points

# Draw points
def draw_points(points, color, size=8):
  t.color(color)
  for x, y in points:
      t.penup()
      t.goto(x, y)
      t.pendown()
      t.dot(size)

# Draw polygon edges
def draw_polygon(points, color):
  t.color(color)
  n = len(points)
  for i in range(n):
      t.penup()
      t.goto(points[i])
      t.pendown()
      t.goto(points[(i+1) % n])

# Draw radial spokes from center to points
def draw_spokes(points, color):
  t.color(color)
  for x, y in points:
      t.penup()
      t.goto(0, 0)
      t.pendown()
      t.goto(x, y)

# Draw star connections skipping points to create open star shapes
def draw_star_connections(points, skip, color):
  t.color(color)
  n = len(points)
  for i in range(n):
      start = points[i]
      end = points[(i + skip) % n]
      t.penup()
      t.goto(start)
      t.pendown()
      t.goto(end)

# Main drawing
for layer in range(layers):
  radius = base_radius + layer * radius_step
  points = polygon_points(n_sides, radius)
  hue = layer / layers
  color = hsv_to_rgb(hue, 0.8, 0.9)
   # Draw polygon outline
  draw_polygon(points, color)
  # Draw points
  draw_points(points, color)
  # Draw radial spokes from center
  draw_spokes(points, color)

  # Draw star connections with increasing skip for open shapes
  skip = 2 + layer  # skip 2,3,4,... points to create open stars
  draw_star_connections(points, skip, color)
# Finish
turtle.done()

