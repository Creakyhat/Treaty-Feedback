# Catch breaking changes

**Compare** (Ctrl+5) shows what changed between two versions of your API, and whether the change will break the
people who use it.

## Compare two versions

* **Compare with saved version** compares your current, unsaved edits with the file on disk. Save a new document first.
* **Compare with file…** compares with any other .yaml or .json file, such as last release's description.

![Comparing Petstore 2.0 with 1.0: 7 breaking changes, 5 warnings and 4 compatible changes, with a suggested version of 2.0.0](images/09-compare.png)

The comparison updates as you keep editing. Click a change to go to that place in your API.

## Reading the result

Each change is classed as:

| Class | Meaning |
|---|---|
| **Breaking** | Existing clients will fail. Release a new major version |
| **Warning** | Some clients may be affected, for example a new value in a response enum |
| **Compatible** | Safe for existing clients |

Turn off **Show compatible changes** to see only the changes that matter.

Treaty suggests the next version number (major, minor or patch). **Apply to info.version** writes it into your
description.

## How changes are judged

Whether a change breaks clients depends on which way the data travels:

* **Requests** (what clients send): making something stricter breaks them, for example a new required property or
  a narrower range.
* **Responses** (what clients receive): making something looser breaks them, for example removing a property they
  rely on or allowing a new type.

Treaty also understands that a 3.0 description rewritten for 3.1 is the same API, and follows renamed models without
reporting them as removed.

**Try it:** open the **Petstore** example, then **Compare with file…** and choose the **Petstore v2** example file.
