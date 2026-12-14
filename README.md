# 🌱 goGreen 

With **goGreen**, you can make your profile look like you've been hard at work... even if you haven't. 
NodeJs script to make commits to the past (or the future) to go green on GitHub.

## About

**goGreen** helps you create commits on your GitHub profile for any date in the past. Whether you want to fill up your contribution graph or even make cool patterns and artwork.

## Getting Started

Follow these steps to bring your contribution graph to life:

1. **Clone this repository**
```bash
git clone https://github.com/fenrir2608/goGreen.git
cd goGreen
```
2. **Install the dependencies**
```bash
npm install
```
3. **Generate the commits**
```bash
node index.js
```
This makes 100 backdated commits (random dates within the past year) in this clone and pushes them to its `origin`, so point `origin` at a repository you own first.

## Room for Improvement

So, you've got the basics down. What's next?

- **Custom Patterns:** Experiment with different patterns on your contribution graph. Maybe spell out your name or create some cool designs.
- **Density Control:** Play around with the number of commits per day to adjust the shades of green.
- **Input Strings:** Convert input strings to X-Y mapped contributions.

## npm Modules Used

- [`jsonfile`](https://www.npmjs.com/package/jsonfile) - Writes the commit timestamp to `data.json`.
- [`moment`](https://www.npmjs.com/package/moment) - Handles date and time manipulation.
- [`simple-git`](https://www.npmjs.com/package/simple-git) - For easy Git commands.
- [`random`](https://www.npmjs.com/package/random) - To generate random numbers for the commits.

## Credits

Huge thanks to [Akshay Saini](https://github.com/akshaymarch7) for the original video behind this project.

## Snapshot note

This repository is a source-only snapshot (2026-12-12) of a local checkout of
[`fenrir2608/goGreen`](https://github.com/fenrir2608/goGreen), copied at
`C:\Users\SA ICT\Desktop\Project Folder\goGreen`. `node_modules/` is excluded —
run `npm install` to recreate it from `package.json` / `package-lock.json`.
Point `origin` at a repository you own before running `node index.js` (see
Getting Started above); the script commits and pushes to the repo it lives in.

### Structure

```
goGreen/
├── index.js       # generates 100 backdated commits (random week/day in the past year)
├── data.json      # rewritten on every commit with that commit's date
├── package.json / package-lock.json
└── README.md
```
