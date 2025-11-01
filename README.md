# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

Add your response here...


*Comparasned between `array object` and array with nested `objects`*

- These are two different ways to save or hold values for our programming. Since both of these can come in handy in different scenarios.

- We can use an `array of objects` when we only want to hold some values, but it's not too much information in each one of the objects.

*Here is an example:*
```
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  }
]
```
- As you can see, everything is pretty straightforward. In other words, there is not too much information to be saved.

- We can use an object of objects when each value can have another value in it.
*Here is an example for an object of objects:*
```
const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  }
]
```
- In this example, we have more information that can be saved in one object because they are related to the object that it represents.

- I would choose the object of objects because that way I can organize my code in a better way, and it's easier to read. Also, it would be easier to access each of the object's properties.

- Both of these blocks of code are useful at the right time. We can use an array of objects when there is a collection of similar elements in an array so we can iterate through it as a list.

- However, an object of objects is a collection of items where each is saved as a pair of keys, such as a key and a value. It's better to use object of objects because it will make the code more readable. 