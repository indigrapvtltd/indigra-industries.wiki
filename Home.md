Welcome to the indigra-industries wiki!
name: Sync labels
on:
  push:
    paths:
      - .github/labels.yml

jobs:
  labeler:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: micnncim/action-label-syncer@v1
        with:
          manifest: .github/labels.yml
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

labels:
  - name: "good first issue"
    color: "7057ff"
    description: "नए contributors के लिए आसान issues"

  - name: "help wanted"
    color: "008672"
    description: "जहां external मदद की ज़रूरत है"

  - name: "documentation"
    color: "0075ca"
    description: "README, guides या docs अपडेट से जुड़े issues"

  - name: "bug"
    color: "d73a4a"
    description: "Errors, problems, या unexpected behavior"

  - name: "enhancement"
    color: "a2eeef"
    description: "नई features या improvements"

  - name: "discussion"
    color: "d876e3"
    description: "Open-ended brainstorming, suggestions"

  - name: "question"
    color: "cfd3d7"
    description: "Contributors या users के सवाल"

  - name: "design"
    color: "fbca04"
    description: "UI/UX, graphics या branding से जुड़े issues"

  - name: "priority: high"
    color: "b60205"
    description: "Urgent काम, तुरंत करना ज़रूरी"

  - name: "priority: medium"
    color: "f9d0c4"
    description: "Important पर थोड़ा समय ले सकता है"

  - name: "priority: low"
    color: "e4e669"
    description: "Optional / future consideration issues"
