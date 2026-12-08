# Index Lab — B+ Tree Explorer

Index Lab is an interactive simulator for learning how B+ tree indexes work. It highlights the pages visited during a search and shows how the tree changes when you insert or delete a key.

## Guided examples

| Example | What it shows |
| --- | --- |
| Find a record | Follow the search from the root to the leaf containing key `77`. |
| Read a range | Find keys from `25` to `65` by following the linked leaf pages. |
| Split a page | Insert `25` into a full leaf and see how the tree splits it. |
| Merge pages | Delete `10` and see how the tree merges pages when a leaf has too few keys. |

Use **Next step** to go at your own pace or **Play** to watch the operation automatically. The **Why this step?** panel explains each change.

## Experiment with your own keys

- Run a search, range query, insertion, or deletion. For an insertion or deletion, reach the final step to apply the change.
- Compare simulated page reads for a B+ tree lookup and a table scan with **16, 64, or 256 records**.
- Review the pseudocode and SQL examples, then try the built-in quiz.

## Run locally

Download `bplus-tree(1).html` and open it in your browser. The HTML, CSS, and JavaScript are all in one file, so no installation is needed.

## References

- [Designed to Scale — Indexes](https://designed-to-scale.vercel.app/#/indexes/1)
- [Algo Lab — Big-O Notation](https://byte-sized-algorithms.vercel.app/#/big-o/1)
- [Protocol Explorer](https://protocolexplorer.org/learn-bitcoin)
