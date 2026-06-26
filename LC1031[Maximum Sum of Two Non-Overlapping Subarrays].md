# LeetCode 1031 - Maximum Sum of Two Non-Overlapping Subarrays

> Tags: Array, Prefix Sum, Sliding Window
>
> Difficulty: Medium

---

# Problem Statement

Given an array `nums` and two integers:

- `firstLen = L`
- `secondLen = M`

Find two **non-overlapping** subarrays such that:

- One has exactly length `L`
- The other has exactly length `M`
- Their total sum is maximum.

The `L` window can come before `M`
OR

The `M` window can come before `L`.

Therefore,

```
Answer =
max(
    helper(L, M),
    helper(M, L)
)
```

---

# First Intuition

When we first read the problem, we usually think

> "Find every L window"

Then

> "For every L window, search every M window"

That becomes

```
O(N²)
```

which is too slow.

We need a way to avoid searching all previous windows repeatedly.

---

# Important Observation

Suppose

```
Current M Window

                ↓

0 6 5 2 2 5 1 9 4
```

Ask yourself:

> Among every L-window before this,
> which one has the largest sum?

Instead of checking them every time,

just remember

```
bestL
```

This changes

```
O(N²)

↓

O(N)
```

---

# Why Kadane Doesn't Work?

Your mentor's problem allowed

```
ANY LENGTH
```

Kadane finds

```
Maximum Subarray
```

whose length can be

```
1

or

5

or

17

or

100
```

It doesn't care.

This problem says

```
Length MUST be exactly L

Length MUST be exactly M
```

Kadane cannot force a fixed size.

So we need

```
Sliding Window
```

instead.

---

# Prefix Sum Refresher

Build

```
prefix[i]

=

sum of first i elements
```

Example

```
nums

2 5 1 9

prefix

0 2 7 8 17
```

Now

Window Sum

```
left .... right

=

prefix[right+1]-prefix[left]
```

Example

```
Sum(1...3)

=

prefix[4]-prefix[1]

=

17-2

=

15
```

Window sum becomes

```
O(1)
```

---

# helper(L, M)

Meaning

```
L window ALWAYS comes before M window

[L] ............ [M]
```

Later we'll swap them

```
helper(M,L)
```

to cover the second arrangement.

---

# What does bestL mean?

This is the most important variable.

It means

```
The maximum sum of every L-window

that ends

BEFORE

the current M-window begins.
```

Think of

```
bestL
```

as

```
Best Left Window
```

---

# Why does the loop start from L?

Suppose

```
L = 3
```

Current M starts at index

```
i
```

If

```
i=0
```

there are

```
0 elements
```

before it.

Impossible.

If

```
i=1
```

Only

```
1 element
```

before it.

Still impossible.

If

```
i=2
```

Only

```
2 elements
```

Still impossible.

Only when

```
i=L
```

do we finally have

```
L elements
```

before the current M window.

Example

```
L=3

Index

0 1 2 3

      ↑

Current M starts

Previous L

0 1 2

Exactly 3 elements.
```

Hence

```java
for(int i=L;i<=n-M;i++)
```

---

# Why is the previous L window

```
[i-L ... i-1]
```

Suppose

Current M starts at

```
i
```

The previous L window

must finish before it.

Therefore

End

```
i-1
```

Length

```
L
```

We know

```
Start

=

End-(Length-1)

=

(i-1)-(L-1)

=

i-L
```

Hence

```
Start = i-L

End = i-1
```

Window

```
[i-L ... i-1]
```

---

# The Three Most Important Lines

These three lines ARE the entire solution.

---

## Line 1

```java
int currentL = prefix[i] - prefix[i-L];
```

Suppose

```
i=4

L=2
```

Then

```
Current L

=

[i-L ... i-1]

=

[2...3]
```

Window

```
5 2
```

Using prefix

```
prefix[4]-prefix[2]
```

Exactly the same window.

So

```
currentL

=

Sum of the newest valid L window.
```

---

## Line 2

```java
bestL = Math.max(bestL,currentL);
```

Meaning

Among ALL previous L windows

keep only

the largest one.

Think

```
bestL

=

Best Friend So Far
```

It never decreases.

It only becomes larger.

---

## Line 3

```java
currentM = prefix[i+M]-prefix[i];
```

Suppose

```
i=4

M=1
```

Window

```
[4...4]
```

Suppose

```
M=3
```

Window

```
[4...6]
```

The formula always works.

---

# One Complete Dry Run

```
nums

0 6 5 2 2 5 1 9 4

L=2

M=1
```

Initially

```
bestL=0

answer=0
```

---

### i=2

Current L

```
0 6

sum=6
```

```
bestL=6
```

Current M

```
5
```

```
answer=11
```

---

### i=3

Current L

```
6 5

sum=11
```

```
bestL=11
```

Current M

```
2
```

```
answer=13
```

---

### i=4

Current L

```
5 2

sum=7
```

```
bestL=11
```

Current M

```
2
```

```
answer=13
```

---

### i=5

Current L

```
2 2

sum=4
```

```
bestL=11
```

Current M

```
5
```

```
answer=16
```

---

### i=6

Current L

```
2 5

sum=7
```

```
bestL=11
```

Current M

```
1
```

```
answer=16
```

---

### i=7

Current L

```
5 1

sum=6
```

```
bestL=11
```

Current M

```
9
```

```
answer=20
```

Done ✅

---

# Algorithm

```
Build Prefix Sum

For every possible M window

    Compute newest L window

    Update bestL

    Compute current M

    Update answer

Repeat

helper(L,M)

helper(M,L)

Return maximum.
```

---

# Complexity

Time

```
O(N)
```

Space

```
O(N)
```

---

# Pattern Recognition

Whenever you see

```
Two Fixed Size Windows

Non Overlapping
```

Immediately think

```
1. Prefix Sum

2. Sliding Window

3. Maintain Best Previous Window

4. Combine
```

---

# Interview Takeaway

Don't memorize

```
LeetCode 1031
```

Remember the pattern

```
Maintain the best left-side information
while scanning the right side.
```

That pattern appears in many Medium problems.
