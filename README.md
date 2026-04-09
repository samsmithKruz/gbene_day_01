
#  Git & GitHub Hands-On Lab

Welcome 👋

This lab is designed to give you **practical, hands-on experience** with Git and GitHub.

By the end of this exercise, you should be able to:
- Understand what version control is
- Navigate commit history
- Move between versions of code
- Create your own commits
- Push your work to GitHub

---

#  What is Version Control?

Version control is a system that helps you:

- Track changes in your code over time
- Go back to previous versions when something breaks
- Collaborate with other developers safely

Think of it like a **time machine for your code**.

---

#  What is Git?

Git is a **version control system** that runs on your computer.

It allows you to:
- Save snapshots of your project (commits)
- View history of changes
- Move between versions

---

#  What is GitHub?

GitHub is a platform that allows you to:
- Store your Git repositories online
- Share your code with others
- Collaborate on projects

---

#  LAB INSTRUCTIONS

Follow each step carefully.

---

##  Step 1: Fork This Repository

1. Go to this repository on GitHub
2. Click the **Fork** button (top right)
3. This creates your own copy of the repo

---

##  Step 2: Clone to Your Local Machine

Copy your forked repository URL, then run:

```bash
git clone <your-repo-url>
cd <repo-name>
````

---

##  Step 3: Explore the Project

Open the project in VS Code:

```bash
code .
```

Take a look at the files.

---

##  Step 4: View Commit History

Run:

```bash
git log
```

You will see a list of commits.

Each commit has:

* A unique ID (hash)
* A message
* A timestamp

---

##  Step 5: Move Between Commits (Time Travel)

Copy one of the commit hashes, then run:

```bash
git checkout <commit-hash>
```

Now open the code files again.

👉 Notice anything different?

You are now viewing the project at a **previous point in time**.

---

##  Step 6: Return to Latest Version

Run:

```bash
git checkout main
```

(If this fails, try `master`)

---

##  Step 7: Create Your Own Change

Modify any file (for example, update a function or log message).

Then save your changes.

---

##  Step 8: Create Your First Commit

Run:

```bash
git add .
git commit -m "Your message describing the change"
```

---

##  Step 9: Verify Your Commit

Run:

```bash
git log
```

You should now see **your commit** at the top.

---

##  Step 10: Switch Between Your Commit and Previous Ones

Use:

```bash
git checkout <commit-hash>
```

Try switching between:

* Your commit
* Older commits

👉 Observe how the code changes.

---

##  Step 11: Push Your Work to GitHub

Run:

```bash
git push origin main
```

---

##  Step 12: Submit Your Work

After pushing:

1. Go to your GitHub repository
2. Copy the URL
3. Submit the link

---

#  What You Should Understand Now

By completing this lab, you should understand:

* Git tracks **snapshots**, not just files
* Each commit is a **save point**
* You can **move back and forth in time**
* GitHub stores your work **online**

---

#  Bonus Challenge (Optional)

1. Create a new file (e.g. `math.js`)
2. Make **3 commits**:

   * Initial version
   * Update it
   * Introduce a bug
3. Use Git to go back to the working version

---

# ❗ Important Notes

* Do not panic if something looks broken — Git allows you to recover
* Always read your terminal output carefully
* Ask questions if you're stuck

---

#  Final Thought

If you understand how to:

* View history (`git log`)
* Move between commits (`git checkout`)
* Save changes (`git commit`)

Then you understand the **core of Git**.

Everything else builds on this.

---

Good luck 🚀