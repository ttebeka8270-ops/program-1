# DEVLOG - Monopoly Circular Linked List Project

---

## Entry 1
**Date:** March 2, 2026  
**Type:** Engineering Decision  
**Task Worked On:** Project setup and circular list structure planning

At the start of the project, I initialized a Git repository to track incremental progress and prevent losing work while debugging pointer logic. I decided to structure the board as a circular linked list with three main pointers: `headNode`, `tailNode`, and `playerNode`.

I considered using only a head pointer and traversing the list to find the tail when inserting new nodes. However, maintaining a `tailNode` allows O(1) insertion and reduces the risk of pointer errors when preserving the circular structure.

Using Git early ensures each major feature (addSpace, printFromPlayer, movePlayer, etc.) can be committed separately and documented clearly.

**Commit(s):** Initial project setup
### Entry 3

**Date:** 2026-03-03  
**Entry Type:** Engineering Decision  
**Task worked on:** DEVLOG restructuring and project organization

**Issue or decision:**  
I reorganized my DEVLOG entries to better reflect the development order of the project (Core A through Core D). I realized that my earlier entries combined multiple features and did not clearly show incremental progress.

**Final resolution:**  
I separated Core A, Core B, Core C, and Core D into distinct entries to clearly document reasoning and feature progression. This better represents my development process and aligns with assignment requirements.