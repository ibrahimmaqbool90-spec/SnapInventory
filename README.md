# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** *((https://snapinventory-2awqrhwhmx2fehy4cucgn5.streamlit.app/))*

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   I chose 0.35 and 0.40. At 0.35 the app found 10 objects in 5 categories (tv 2, chair 3, potted plant 1, keyboard 1, book 3). At 0.40 it dropped to 3 objects (1 tv, 1 chair, 1 potted plant) because the weaker guesses were removed.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   The filter_predictions() function in inventory.py controls it. It loops through the predictions and keeps only those whose confidence is greater than or equal to the threshold, returning them in a new list.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   If the threshold is too low, wrong guesses (like a plant labelled "tv") get counted, so the stock count is inflated. If it is too high, real items are missed, so the system may show less stock than there really is and trigger needless reordering.
