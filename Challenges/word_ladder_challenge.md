# Word Ladder — Shortest Transformation Sequence

Problem
- Given two words (start and end) of the same length and a dictionary of valid words, find the shortest sequence of words that transforms `start` into `end`.
- Each step must change exactly one letter and result in a valid word in the dictionary.
- Return the sequence (including `start` and `end`). If no sequence exists, return `None` or an empty list.

Requirements
- Implement a function:
  ```python
  def find_ladder(start: str, end: str, word_list: Iterable[str]) -> Optional[List[str]]:
      ...
  ```
- The `word_list` may contain many words (e.g., 10k+). The implementation should be reasonably efficient.
- Use BFS (breadth-first search) to guarantee the shortest path.
- Words are case-insensitive (treat as lowercase).
- If `start == end`, return `[start]`.
- Decide and document whether `start` and/or `end` must appear in `word_list` or whether they are added automatically. (Common choices: accept `start` even if not in `word_list`; require `end` to be present or add it.)
- Avoid revisiting words; use appropriate data structures for O(1) membership checks.

Example
- start = "hit", end = "cog", word_list = ["hot","dot","dog","lot","log","cog"]
- One valid shortest ladder: `["hit","hot","dot","dog","cog"]`

Hints
- Represent the dictionary as a `set` for O(1) lookups.
- For BFS neighbor generation: for each position in the word, substitute letters `'a'` to `'z'` and check membership.
- Keep a parent map to reconstruct the path once you reach `end`.
- Consider early exit if `end` is not in the dictionary (unless you add it).
- For speed on large dictionaries, consider bidirectional BFS (optional stretch).

Suggested test cases (put these into your notebook or test harness)
```python
def run_basic_tests(find_ladder):
    wl = ["hot","dot","dog","lot","log","cog"]
    assert find_ladder("hit","cog",wl) in (
        ["hit","hot","dot","dog","cog"],
        ["hit","hot","lot","log","cog"],
    )
    assert find_ladder("hit","cog",["hot","dot","dog","lot","log"]) is None
    assert find_ladder("same","same",["same"]) == ["same"]
    print("Basic tests passed")
```

Reference solution (single-direction BFS)
> This reference is intentionally straightforward and readable. Use it as a starting point; you can later optimize with bidirectional BFS.

```python
from collections import deque
from typing import Iterable, List, Optional

def find_ladder(start: str, end: str, word_list: Iterable[str]) -> Optional[List[str]]:
    start = start.lower()
    end = end.lower()
    word_set = set(w.lower() for w in word_list)

    # Decide behavior: accept start even if not in word_list; require end in word_list
    if start == end:
        return [start]
    if end not in word_set:
        return None

    queue = deque([start])
    parents = {start: None}
    word_len = len(start)

    while queue:
        word = queue.popleft()
        # generate neighbors
        for i in range(word_len):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                if c == word[i]:
                    continue
                neigh = word[:i] + c + word[i+1:]
                if neigh in word_set and neigh not in parents:
                    parents[neigh] = word
                    if neigh == end:
                        # reconstruct path
                        path = []
                        cur = end
                        while cur is not None:
                            path.append(cur)
                            cur = parents[cur]
                        return path[::-1]
                    queue.append(neigh)
    return None
```

Stretch goals
- Return all shortest ladders (not just one). This requires tracking multiple parents and performing a BFS layered traversal, then backtracking all shortest paths.
- Implement bidirectional BFS to speed up searches on very large dictionaries.
- Allow words of varying length by defining transformations as insertion/deletion/substitution (becomes an edit-distance path problem).
- Visualize the word graph (nodes = words, edges = single-letter transforms) and highlight the path.
- Add CLI or notebook widget so users can test arbitrary start/end/word lists.

Complexity notes
- Naive neighbor generation cost per word: O(L * 26) where L is word length.
- If N is number of words, worst-case BFS explores O(N) words giving ~O(N * L * 26) membership checks; using a `set` keeps each check O(1).
- Bidirectional BFS can reduce exploration to roughly O(2 * b^(d/2)) where b is branching factor and d is distance between start and end.

Usage suggestions
- Put this file in your repository (e.g., docs/ or challenges/) and add a corresponding Jupyter notebook that:
  - Implements `find_ladder`.
  - Runs the test cases.
  - Benchmarks single-direction vs bidirectional BFS on larger word lists.
- If you want, I can:
  - Add a ready-to-run Jupyter notebook version.
  - Provide a bidirectional BFS implementation.
  - Open a PR that adds both the markdown and a notebook to this repo.

Good luck and have fun practicing!