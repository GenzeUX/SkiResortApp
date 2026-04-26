# Data Model

## Resort

- id
- name
- location
- imageURL

## Equipment

- id
- resortId
- name
- type
- description
- price
- imageURL

## Instructor

- id
- resortId
- name
- description
- price
- rating
- imageURL

## Booking

- id
- userId
- resortId
- bookingType
- relatedEntityId
- date
- timeSlot
- status

## User

- id
- firstName
- lastName
- phone
