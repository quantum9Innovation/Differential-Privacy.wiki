P.S. Already know what differential privacy is? Skip to the second part of this article.

## No, seriously? What is it?

If you've stumbled upon this repository 😨 , opened your computer and just randomly saw this 😕 , or perhaps you were blasted at supersonic speed into the space-time continuum 👨‍🚀  and managed to peek a quick glance at this repository, you might have absolutely no clue what differential privacy is, and that's completely fine! Differential privacy allows for data to be preserved while making sure that attackers cannot gain access to an individual's data. Even if you publish summary statistics (like average age of participants, unlabeled addresses of participants, etc.), attackers can gain access to *individual* data (like age of *each* participant, *labeled* addresses of participants, etc.). In order to achieve this, differential privacy slightly changes the actual dataset to make sure that any uncovered data will not give away personal information.

## How do I get started?

First, download the setup.py file (which includes important imports needed for a specific version). If you'd like to checkout the latest version, head to the releases tab and select the latest stable release (it should look something like this `v1.0` and **not** like this `alpha-v1.0`)