## Objective

The program is a diary application. Users store data about the course of their own life in the system. The objective is to collect information about a person's activities for further analysis. Life activities are described as events. An event (mathematically) is a function that uniquely depends on generalized coordinates (where), time (when), and has a description (what). Events are related to other entities, such as resources.

At any given moment, a person performs a specific action. An event is characterized by the following parameters:

Description of the event (what happened)
Coordinates: datetime (time interval), location (where)
Resources involved (expenditure and income)
For example, in the diary, one might record an event like this: "From 18:15 to 18:20, I made myself a cup of tea at home." Resource expenditures include 300 ml of water, 2 teaspoons of sugar, 3 grams of black tea, along with related actions and expenses associated with the action of "washing the cup."

## Goal

The program aims to:

Observe one's own life and collect information for future analysis.
Strengthen control over actions and expenses.
Manage resources.

## Structure

The system consists of the following modules:

REST API in PHP (Laravel), which serves as the database and wrapper for operations on it.

## Entities

### Event

title
description
Has many Coordinate
Has many Resource

### EventGroup

### Coordinate

x
y
z
t
Has many Event
Has many Location

### Location

title
description
coordinate_id

Is named fixed space coordinates, without time.
Used for simplicity in setting/getting and filtering coordinate data.

Belongs to Coordinate

### Resource

title
description
amount
resource_type_id
Belongs to ResourceType
Has many Event

### ResourceType

title
description
Has many Resource

### User

Default Laravel User

## Database (DB)

The database schema and relationships among entities described above are implemented in the database.
This system allows users to maintain a diary of events, including their descriptions, coordinates, resources involved, and more, with the goal of tracking and analyzing various aspects of their life.