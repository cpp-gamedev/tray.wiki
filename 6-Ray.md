## Introduction

A ray is a line with a fixed starting point (but no endpoint). This can be modelled using two vectors: a position and a direction.

## Code

### Unit Vectors

A unit vector is simply one whose length is exactly `1.0`. They are useful to indicate directions, since the magnitude of such a vector is mostly irrelevant, and also for further computation as the magnitude is always 1. We shall encapsulate this invariant in a class:

