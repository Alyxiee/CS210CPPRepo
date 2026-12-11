# PA3 reflection

## 1. The `[]` trap

In this code, `indexOf` is `const`, so replacing its body with `return index_[name];` would fail to compile. If the lookup were allowed to change the map, typing `Zed` on the sample network would insert `Zed` with the default integer value of 0. A search from Zed to Ben would then use Ava's vertex and report one degree. The stats would show 18 names in the index even though there are still only 17 people.

## 2. Two shortest paths

The program prints `Kai -> Luz -> Milo -> Nia`, which takes three friendships. The file adds Kai's edge to Jade first and his edge to Luz second. Because `addEdge` puts each neighbor at the front, BFS queues Luz before Jade. Luz discovers Milo first, so Milo keeps Luz as his parent even when Jade reaches him at the same distance.

## 3. BFS or DFS

BFS checks everyone one friendship away before moving on to people two friendships away. That makes the first distance it assigns to a person the shortest possible. For example, Ava is friends with both Cruz and Ben, and Cruz also knows Ben. A DFS following Ava's chain would visit Cruz first and could report `Ava -> Cruz -> Ben`. BFS already discovers Ben while processing Ava, so it prints the direct, one-step path.

## 4. Big O

One call to `degreesOfSeparation` takes **O(V + E)** in the worst case. BFS initializes V entries in each array, queues each reachable person once, and sees each reachable friendship from both ends. Reconstructing and printing the path takes at most O(V) more steps.

For P people and F friendships, the name-index work in `load` averages **O(P + F)**. There is also a duplicate-edge check: for each friendship, `hasEdge` walks the first person's existing neighbor list. If S is the total number of neighbor entries scanned during loading, the whole load averages **O(P + F + S)** over hash lookups, or **O(P + F)** when friend lists stay short. If every name lands in one bucket, adding the P names can take O(P²), and the two lookups for each friendship can take O(PF) altogether. The edge scans also fit within O(PF), so the full worst-case bound is **O(P² + PF)**, treating name and bio lengths as bounded.

## 5. Double pointers

Both `adj_` and PA2's `choices_` point to arrays of pointers. In PA2, a slot was one choice leading to a child scene. Here, slot `adj_[v]` belongs to one vertex and points to the first node in that person's friend list. Quill has no friends and still needs a slot containing `nullptr`. That is why the array has room for one head per possible person, while a friendship adds two linked nodes.

## 6. The handheld game jam

The network follows 15 fictional people at a handheld game jam. Ten are connected through a ferry adventure, four through a pinball game, and Quill brings a solo fishing game and knows nobody else in the file.

The shortest path from Pip to Kit took seven friendships: `Pip -> Moss -> Lark -> Hex -> Dot -> Fern -> Odo -> Kit`. The group search found the crews of ten and four, plus Quill in a group of one. The surprise was that Pip has only two friends but gets *two* suggestions with two mutual friends each. Both Rue and Lark know both of Pip's friends, Tess and Moss.
