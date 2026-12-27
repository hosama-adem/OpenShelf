# Troubleshooting

Help for common problems when contributing to or browsing OpenShelf.

## My pull request check failed

- Open the failed check and read the first error message. It usually names the file and line.
- Compare your entry with the template in the templates folder and with CONTRIBUTING.md.
- Check for missing required fields, broken Markdown links, and entries placed in the wrong collection.
- Push a fix to the same branch. The checks run again automatically.

## My entry does not appear in the collection

- Confirm the file is in the correct folder under collections and follows the naming pattern used by neighbouring entries.
- Make sure the entry is not a duplicate of a tool already listed. Search the repository for the tool name.
- Check that your pull request has been merged. Entries only appear after merge.

## A link in the library is broken

- Open an issue or a small pull request that updates or removes the dead link.
- If the tool moved, link to its new official home rather than a mirror.

## I cannot fork or push

- Fork the repository first, then push to a branch in your own fork.
- If Git asks for credentials, use a personal access token or SSH key as described in the GitHub docs.

## Still stuck?

Open an issue with a link to your pull request or entry, what you expected, and the exact error message you saw.
