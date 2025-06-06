One [feature request](https://github.com/lankeami/gitping/issues/23) that was raised, was the ability to watch Pull Requests and Issues without the need to comment or interact with them. This page will go into detail on how we effectively manage such a feature.

## The Request

As a developer, I'd like to watch specific PRs and their updates. I might not be mentioend on them, and they are not my own, but I do want to keep up to date on their updates.

## The Proposed Solution

v1. Create a tab tha thas a simple form at the top. This will allow a user to drop the URL to a Pull Request or Issue that they want to follow. Upon submitting the form, we store that URL as part of a list of `watched` Pull Requests or Issues. When we fetch the Pull Requests and Issues, we'll also need to fetch the watched one.

![image](https://github.com/user-attachments/assets/734c11a2-b2fa-458b-8f37-99a7975d466f)
