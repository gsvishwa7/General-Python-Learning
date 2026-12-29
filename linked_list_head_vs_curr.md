# Why does `build_linked_list` need `curr = head`?

From `listnode_treenode_starter_guide.ipynb`:

```python
def build_linked_list(values: list) -> Optional[ListNode]:
    """Convert a Python list like [1, 2, 3] into 1 -> 2 -> 3 -> None."""
    if not values:
        return None
    head = ListNode(values[0])
    curr = head
    for v in values[1:]:
        curr.next = ListNode(v)
        curr = curr.next
    return head
```

## Question

Why is this function defining `curr = head` at all? Couldn't I just set `head.next = ListNode(v)` inside the loop?

## Answer

No, because `head` never moves, so `head.next = ListNode(v)` would overwrite the same link on every pass. With `[1, 2, 3, 4]`:

```
v=2:  1 -> 2
v=3:  1 -> 3      (2 is lost)
v=4:  1 -> 4      (3 is lost)
```

You'd always end up with just the first and last values.

Each new node has to attach to the current end of the list, and that end keeps moving. `curr` tracks it:

```
start:  head=1, curr=1
v=2:    1 -> 2              curr=2
v=3:    1 -> 2 -> 3         curr=3
v=4:    1 -> 2 -> 3 -> 4    curr=4
```

You could move `head` itself (`head.next = ListNode(v); head = head.next`), and the links would be built correctly. But then `return head` would give you the last node, and since the links only go forward, you couldn't get back to the start.

So you need two variables: `head` remembers where the list starts, and `curr` walks along to where it ends.

`curr = head` doesn't copy the node. Both names point to the same object, so the first `curr.next = ...` also changes what `head.next` is. After `curr = curr.next`, `curr` points to a different node, while `head` stays where it was.
