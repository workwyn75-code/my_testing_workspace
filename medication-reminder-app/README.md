# Medication Reminder App

A class prototype. Made-up data only. Not for real medicine use.

After a doctor visit, a patient photographs a medication label, checks the details, and gets a reminder when it is time to take the medicine. A simple chatbot answers simple questions only.

Owner: Edwin. Date: 2 December 2026.

## How it works

1. **Photograph.** Take a photo of the medication label with the phone camera, or pick a photo. Or tap "Use a made-up sample label".
2. **Capture.** Fill in the patient name, medicine name and dose, and when and how to take it. The made-up sample is Maya Lim, Paracetamol 500mg, 2 tablets morning and night for 5 days, with or after food, from Green Valley Pharmacy, 123 Example Street.
3. **Check.** This is the approval point. Nothing is saved and no reminder is set until the patient checks every field and confirms. Reminder times come from the label first. Morning and night gives 8:00 am and 8:00 pm. Tap "Customise my times" to change, add or remove a time, or reset to the label times. The check step shows label times and reminder times side by side.
4. **Remind + Ask.** The phone alerts the patient at each dose time. Tap "I took it", snooze, or remove the medicine. Use the 10-second test reminder to check the alert works. The chatbot answers simple FAQs from a built-in list of 14 fixed topics. Hard or personal questions are sent to a doctor or pharmacist.

## How to run it

Open `index.html` in a phone browser, or open the live page:

https://workwyn75-code.github.io/my_testing_workspace/medication-reminder-app/

Allow notifications if the phone asks. Nothing is saved after the page closes, so set the medicine again if you close the page.

## What it does not do

- It does not read the photo by itself yet. The patient types what the label says, then checks it.
- It does not give medical advice.
- It has no real chatbot tool, no real medication database, no server and no database. The chatbot is plain JavaScript in the same file, with fixed answers. No Claude, no Tidio, no API.
- It uses made-up data only. No real patient name, no real prescription, no real label photo.

## Further improvements (not built yet)

These are ideas for a later version. None of them is in this prototype.

1. **A real chatbot tool, like Tidio.** Replace the built-in FAQ list with Tidio, so the chatbot can learn from an approved FAQ knowledge base, answer simple questions at any time, and hand hard or personal questions to a doctor or pharmacist. See: https://www.tidio.com
2. **A link to a real external medication information database, like MIMS Singapore.** Look up a medicine in MIMS Singapore to check its dose, how to take it, side effects and warnings, from a trusted source. See: https://www.mims.com/singapore — MIMS is made for healthcare professionals, so access, cost and who may use it would need to be checked first. It would never replace a doctor or pharmacist.
3. **Real camera use to capture the data.** Use the camera and text reading (OCR) to read the label and fill in the name, dose and times by itself. The patient would still check and correct every field before saving. Blurry labels, small print and different label layouts would need testing. Photos of real labels must stay private, be deleted after reading, and never be shared or stored online.
4. **Reminders that last.** Save reminders so they still work after the page is closed, with the patient's permission.
