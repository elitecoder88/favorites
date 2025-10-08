# Project 1: Favorites Application

This is a Anchor app using **Program Derived Addresses (PDAs)** to store data for a user, while leveraging Anchor’s built-in account checks to ensure that only the owner of the data can modify it.

---

## Favorites Program Overview

The Favorites program teaches you how to:

- Use **PDAs** to securely associate data with a user.
- Apply **Anchor's account constraints** to enforce permissions.
- Build, test, and deploy a basic Solana program with Anchor.

---

## Resources

- [Anchor Documentation](https://book.anchor-lang.com/)
- [Solana Documentation](https://docs.solana.com/)
- [Solana Playground](https://beta.solpg.io/)
- [Rust Language Book](https://doc.rust-lang.org/book/)

---

## Running the Project

To run this project locally:

1. Clone the repository.
2. Install dependencies:
   ```bash
   npm install
   anchor build
   anchor test
