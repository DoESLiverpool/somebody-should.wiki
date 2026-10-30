# Equipment tagging at DoES

Something broken, unsafe, or needing attention? **Log it, then tag it.**

<img width="768" height="1024" alt="The stocked maintenance tag plate under the Liver Bird light" src="https://github.com/user-attachments/assets/ff25f15f-2c52-445a-8baf-6012c431ed89" />


The maintenance tag plate lives in the **main space, under the Liver Bird light**. It holds:

| What | Colour / look | Use it when |
| --- | --- | --- |
| **OUT OF SERVICE** card | Red plastic | Do not use this machine |
| **MAINTENANCE REQUIRED** card | Yellow plastic | Usable with caution; something needs fixing |
| Paper gift tags + elastic | White paper | Always: write the GitHub issue number on these |
| Pen | In the front channel | Fill in the paper tag |

Plastic cards are reusable. Paper tags are disposable (hang them with the elastic).

---

## Quick flow

```mermaid
flowchart TD
  A["You notice a problem"] --> B{"Can you fix it safely right now?"}
  B -->|Yes| C["Fix it"]
  C --> D{"Worth recording?"}
  D -->|Yes| E["Open a somebody-should issue and close it when done"]
  D -->|No| Z["Done"]
  B -->|No| F["Open a somebody-should issue"]
  F --> G["Note the issue number e.g. 2240"]
  G --> H{"Is the machine unsafe or unusable?"}
  H -->|Yes do not use| I["Take a RED OUT OF SERVICE card"]
  H -->|No use with care| J["Take a YELLOW MAINTENANCE REQUIRED card"]
  I --> K["Write the issue number on a paper tag"]
  J --> K
  K --> L["Hang paper tag and plastic card on the machine"]
  L --> M["Add labels on the GitHub issue Tool plus Broken or Maintenance or Bug"]
  M --> N["Leave the plate tidy pen back in the slot"]
```

---

## Step by step

### 1. Log the issue first

Open a new issue:

**https://github.com/DoESLiverpool/somebody-should/issues/new**

Keep it [S.M.A.R.T.](https://github.com/DoESLiverpool/somebody-should/blob/master/CONTRIBUTING.md): what broke, where it is, and what “fixed” looks like.

You need the **issue number** (e.g. `#2240`) before you walk over to the machine. That number is the link between the physical tag and the tracker.

### 2. Choose the right plastic card

```mermaid
flowchart LR
  Q{"Can someone safely keep using this?"} -->|No| R["RED OUT OF SERVICE"]
  Q -->|Yes but be careful| Y["YELLOW MAINTENANCE REQUIRED"]
```

| Card | Means | Typical GitHub labels |
| --- | --- | --- |
| **OUT OF SERVICE** (red) | Do not use. Power off / leave alone if that is safer. | Tool label + **`Broken`** |
| **MAINTENANCE REQUIRED** (yellow) | Proceed with caution. Something still needs doing. | Tool label + **`Maintenance`** (routine) or **`Bug`** (one-off / transient) |

<img width="1024" height="768" alt="Red OUT OF SERVICE cards in the plate" src="https://github.com/user-attachments/assets/fd1853b7-c3d2-4de4-9e5b-813a70f1ea88" />

<img width="1024" height="768" alt="Yellow MAINTENANCE REQUIRED cards in the plate" src="https://github.com/user-attachments/assets/8228ec30-a489-4a6d-a6de-2a0aa5535077" />


If you are unsure, prefer **red / OUT OF SERVICE**. Safer for the next person.

### 3. Fill a paper tag

<img width="1024" height="768" alt="Paper tags, elastic strings, and the pen channel" src="https://github.com/user-attachments/assets/719ed57e-2f04-4e93-8cc5-4b82c7461d54" />


1. Take a paper tag and the pen from the plate.
2. Write clearly:
   - **Issue number** (e.g. `#2240`): required
   - Short note (optional): what failed, date, your name
3. Put the elastic through the reinforced hole.
4. Hang the paper tag on the machine (handle, frame, or somewhere obvious, not covering a safety switch).
5. Clip or hang the matching **red or yellow** plastic card with it so the status is visible from across the room.

The plastic cards already say “GIT ISSUE NUMBER ON TAG”; that means the **paper** tag. You do not need to write on the plastic.

<img width="768" height="1024" alt="Example: red OUT OF SERVICE card and paper tag hung on a machine" src="https://github.com/user-attachments/assets/391b7645-95ba-4fca-a314-4862af4b446f" />


### 4. Label the GitHub issue

On the issue sidebar, add:

1. The **Tool:** label for that machine (if it has one)
2. **`Broken`**, **`Maintenance`**, or **`Bug`** as above
3. A **Room:** or priority label if you know them (`1 - Must DoES`, etc.)

Full label guide: [CONTRIBUTING.md](https://github.com/DoESLiverpool/somebody-should/blob/master/CONTRIBUTING.md)

### 5. When it is fixed

```mermaid
flowchart TD
  A["Machine is fixed"] --> B["Remove paper tag and plastic card"]
  B --> C["Bin or recycle the paper tag"]
  C --> D["Return the plastic card to the plate"]
  D --> E["Close the GitHub issue add a short comment saying what fixed it"]
  E --> F["Remove Broken Maintenance or Bug if you are closing the issue"]
```

Do **not** leave a red or yellow card on a working machine. The next person will trust the tag.

---

## What lives on the plate

<img width="1024" height="768" alt="Overview of the filled plate" src="https://github.com/user-attachments/assets/a8e4ac0f-cef3-41b6-b513-7f5456118aba" />


| Bay on the plate | Contents |
| --- | --- |
| **OUT OF SERVICE** | Red plastic cards |
| **MAINTENANCE** | Yellow plastic cards |
| **PAPER** | Blank gift tags (hole toward the string bay) |
| **STRING** | Spare elastics (drop them through the slot in the divider) |
| **PEN** | Biro / Sharpie |

If the plate is empty of paper tags or the pen has wandered, open a shopping / supplies issue on somebody-should, or restock it yourself.

---

## Wall note (short version)

You can print or pin this next to the plate:

> **Broken kit?**
>
> 1. Open an issue → [somebody-should / new](https://github.com/DoESLiverpool/somebody-should/issues/new)
> 2. Write the **#number** on a paper tag
> 3. Hang it with a **red** card (do not use) or a **yellow** card (use with care)
> 4. When fixed: take the tags off, return the plastic card, close the issue

---

## Tips

- **Issue first, tag second.** A card without a number is hard to follow up.
- **One issue per failure** when you can. Reuse the same number if you are updating the same fault.
- **No GitHub account?** Ask someone in the space to open the issue with you, or leave a clear note and ask them to file it, then tag once you have the number.
- **Health & safety / PAT fails** still get a red card and a `Broken` (and usually `Health & Safety`) label.
- Plastic cards are 3D-printed; if you run out, reprint from the plate / tag project files rather than leaving machines unmarked.

*Further post with access to the STL files coming soon. 
