# Documentation: Google Colab Auto-Clicker

## Overview
The **Google Colab Auto-Clicker** is a lightweight userscript designed to keep your Google Colab notebooks running smoothly without manual intervention. 

When running long machine learning or data processing tasks, Google Colab often pauses execution to ask "Are you still there?" or warns you about code execution with a "Run anyway" prompt. This script automatically detects and clicks these specific buttons in the background, ensuring your code continues to execute while you are away.

### Features
* **Automated Clicking:** Automatically clicks buttons containing "Run anyway", "Allow", and "Connect to Google Drive".
* **Shadow DOM Penetration:** Successfully navigates Colab's complex, hidden website structure to find buttons that standard clickers miss.
* **Human-like Interaction:** Simulates actual mouse events (`mousedown`, `mouseup`, `click`) to bypass basic bot-detection mechanisms.
* **Lightweight:** Runs quietly in the background every 2 seconds without slowing down your browser.

---

## Prerequisites
To use this script, you will need a **Userscript Manager** installed in your web browser. We recommend one of the following free extensions:
* **Tampermonkey** (Available for Chrome, Firefox, Safari, Edge)
* **Violentmonkey** (Available for Chrome, Firefox, Edge)

---

## Installation Guide

### Step 1: Install a Userscript Manager
If you haven't already, install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/) from your browser's extension store.

### Step 2: Create a New Script
1. Click the puzzle piece icon (Extensions) in the top right of your browser.
2. Click on your Userscript Manager (e.g., Tampermonkey).
3. Select **Dashboard** or **Create a new script**.

### Step 3: Add the Code
1. In the text editor that appears, **delete all existing code**.
2. Copy and paste the complete script below into the editor:

```javascript
// ==UserScript==
// @name         Colab Auto-Clicker
// @namespace    http://tampermonkey.net/
// @version      1.0
// @description  Automatically clicks "Run anyway" and "Allow" in Google Colab.
// @author       Toba Adesugba
// @match        https://colab.research.google.com/*
// @icon         https://www.google.com/s2/favicons?sz=64&domain=google.com
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // The phrases the script will look for and click
    const targetPhrases = ['run anyway', 'allow', 'connect to google drive'];

    // Simulates a realistic human mouse click
    function simulateClick(element) {
        const mouseEvents = ['pointerdown', 'mousedown', 'pointerup', 'mouseup', 'click'];
        mouseEvents.forEach(eventType => {
            const event = new MouseEvent(eventType, {
                view: window,
                bubbles: true,
                cancelable: true,
                buttons: 1 
            });
            element.dispatchEvent(event);
        });
    }

    // Scans the page (including hidden Shadow DOMs) for target buttons
    function findAndClickButtons(rootNode) {
        const elements = rootNode.querySelectorAll('*');

        for (let el of elements) {
            if (el.tagName.toLowerCase().includes('button') && el.textContent) {
                const btnText = el.textContent.toLowerCase().trim();

                if (targetPhrases.some(phrase => btnText.includes(phrase))) {
                    simulateClick(el);
                    console.log(`Auto-Clicker clicked: "${btnText}"`);
                    return true;
                }
            }

            if (el.shadowRoot) {
                const found = findAndClickButtons(el.shadowRoot);
                if (found) return true;
            }
        }
        return false;
    }

    // Runs the scanner every 2 seconds
    setInterval(() => {
        findAndClickButtons(document.body);
    }, 2000);

})();
```

### Step 4: Save and Enable
* **Tampermonkey:** Go to **File > Save** (or press `Ctrl+S` / `Cmd+S`).
* **Violentmonkey:** Click the **Save & Close** button in the upper right.

Ensure the toggle switch next to the script in your dashboard is turned **On**.

---

## How to Use
Once installed and enabled, the script requires **zero manual configuration**. 

1. Navigate to your [Google Colab Notebook](https://colab.research.google.com/).
2. Run your code cells normally.
3. If a warning modal or connection prompt appears, do nothing. The script will automatically detect it and click the appropriate button within 2 seconds.

---

### Is this safe to use?
Yes! The script runs entirely locally on your own machine. It does not send any data to external servers, and it only targets the specific URLs matched in the metadata block (`https://colab.research.google.com/*`).
