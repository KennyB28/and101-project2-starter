# Project 2 - Kotlin Debug-a-thon

Submitted by: **Kenny Benton Jr.**

## Description

This project involved debugging and fixing 6 broken Kotlin Activities in an Android app. Each challenge had a different type of bug that needed to be identified and corrected.

## Completed User Stories

### Required Features
- [x] Challenge 0: Hello World - Fixed ClassCastException
- [x] Challenge 1: Number Sum (2 + 2) - Fixed String to Integer casting
- [x] Challenge 2: Current Day - Fixed Resources NotFoundException
- [x] Challenge 3: Random Color - Fixed infinite recursion/stack overflow
- [x] Challenge 4: Print List - Fixed ArrayIndexOutOfBoundsException
- [x] Challenge 5: Favorite Number - Fixed NullPointerException

## Video Walkthrough

Here's a walkthrough of all 6 challenges working correctly:

[Video Walkthrough](https://drive.google.com/file/d/1z-26gqKURxSzzwxxao6v6hh1sU6YKUJc/view?usp=sharing)

## Bug Fixes Summary

**Challenge 0 - Hello World:** Changed `404 as Context` to `this` to fix ClassCastException
**Challenge 1 - Number Sum:** Changed `"2" as Int` to `"2".toInt()` to properly convert String to Int
**Challenge 2 - Current Day:** Changed `getString(getDayOfMonth())` to `getDayOfMonth().toString()` to fix Resources error
**Challenge 3 - Random Color:** Removed recursive `getRandomColor()` call to fix infinite loop
**Challenge 4 - Print List:** Changed loop condition from `0 until words.size + 1` to `0 until words.size` to fix array bounds
**Challenge 5 - Favorite Number:** Changed `null!!` to `15` to fix NullPointerException

## Notes

- Practiced debugging techniques by identifying and fixing different types of runtime exceptions
- Learned common Kotlin/Android mistakes and how to resolve them
- Each fix required understanding the root cause of the error before implementing the solution

## License

```
Copyright [2026] [Kenny Benton Jr.]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
