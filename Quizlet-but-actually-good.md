other wiki [here](https://github.com/ABCambridge/quizlet/wiki/Quizlet-But-Good-%E2%80%90-Home). Will migrate eventually.

# Contents 


# Deliverables

## Deliverable 2: Organization

<img width="1056" height="816" alt="org-chart" src="https://github.com/user-attachments/assets/c21e03da-8cb3-4ecb-a780-a5c5bcaf205e" />

## Deliverable 1: Team Members
- Andrew Cambridge
- Anna Egbert
- Brayden Walker
- Connor Harvey
- Ethan Rushforth
- Justin Palmer

# Proposal

Quizlet (and other similar apps) are cool, but I feel like there's a lot of room for improvement. I'd like to make my own quiz app, except with a few features that I like:

- Auto-generate questions
  - give it a text prompt to fill with random\* (with optional bounds / rules) numbers, and calculate what the answer would be with an accompanying formula
- "key words" that need to be included in a text answer, so you can get "close enough" without having to match the exact wording
  - maybe do some sort of local, small AI model to see if the meaning matches? could retrain/redesign an open source one if needed

This would all be in addition to the standard "type the exact response" flashcards that one usually expects.
Could also be good to make some quick way to write these, like a CSV or custom storage file.

# Meeting Notes

## 9/22
<ol>
  <li>
    <b>Group Roles</b>
    <ul>
      <li>Project manager intern (unpaid*): Ethan Rushforth</li>
      <li>Chief Architect: Connor Harvey</li>
      <li>What are we good at?</li>
      <li>
        Organization affects architecture, so we can set aside specifics until
        after we have an idea of what we’re making
      </li>
    </ul>
  </li>
  <li>
    <b> What features do we want to include?</b>
    <ul>
      <li>
        Essential
        <ul>
          <li>Normal flashcards - with user-specified subsets</li>
          <li>Flashcard Quizzes</li>
          <li>Toggleable settings</li>
          <li>Test mode</li>
          <li>Save/load flashcard files (csv for now)</li>
        </ul>
      </li>
      <li>
        Target
        <ul>
          <li>UI interface</li>
          <li>Auto-generated questions</li>
          <li>
            Flashcard Plus (generate random values for the assigned variables
            within)
          </li>
        </ul>
      </li>
      <li>
        Stretch
        <ul>
          <li>
            AI- powered concept checking (NOT word-for-word answer required)
          </li>
          <li>Website/cloud storage + accounts</li>
          <li>Games (hangman???)</li>
        </ul>
      </li>
      <li>
        Super-stretch
        <ul>
          <li>Mobile app</li>
        </ul>
      </li>
    </ul>
  </li>
</ol>
<b>Notes</b>
<ul>
  <li>
    DevOps
    <ul>
      <li>
        Andrew
        <ul>
          <li>environments</li>
          <li>maintaining linting and coding style</li>
          <li>packaging and configuration</li>
          <li>CI/CD</li>
        </ul>
      </li>
    </ul>
  </li>

  <li>
    UI department
    <ul>
      <li>Ethan - double duty as project manager</li>
      <li>Justin - Frontend development</li>
    </ul>
  </li>
  <li>Connor - Chief Architect/ Business Logic</li>
  <li>
    Function Logisticians (under connor(?))
    <ul>
      <li>Anna</li>
      <li>Brayden</li>
    </ul>
  </li>
  <li>Work in pairs—non-hierarchal</li>
  <li>Andrew + Justin: UI & DevOps</li>
</ul>

