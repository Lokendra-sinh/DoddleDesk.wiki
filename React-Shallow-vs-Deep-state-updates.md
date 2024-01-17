**While working with react and canvas, I observed that sometimes React (and by extension, Recoil) often performs shallow comparisons on state updates. If you're mutating or changing a property directly within each element object and then setting the state with what React assumes to be the 'same' objects, it might not detect a change. so the key idea is to always perform a deep comparison on the previous state for state updates to ensure React recognizes the changes.**

Instead of this:

![image](https://github.com/Lokendra-sinh/DoddleDesk/assets/138028282/ec5a2a2e-3722-49bf-88b6-1ba65368f7c3)


Do this:

![image](https://github.com/Lokendra-sinh/DoddleDesk/assets/138028282/d1cbb892-1e41-419d-968e-0a4c1a4bb89a)
