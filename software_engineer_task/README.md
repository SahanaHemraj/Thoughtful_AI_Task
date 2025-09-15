# 📦 Package Sorting Function

This project implements the **FDE Technical Screen** challenge.  
The task is to write a function that determines how packages should be dispatched in a robotic automation factory based on their **volume** and **mass**.

---

## 🚀 Objective
Sort packages into the correct stack using the following rules:

- A package is **bulky** if:
  - Its volume (Width × Height × Length) is **≥ 1,000,000 cm³**, OR
  - Any one of its dimensions is **≥ 150 cm**.
- A package is **heavy** if its mass is **≥ 20 kg**.

### Stack Rules
- **STANDARD** → Not bulky **and** not heavy  
- **SPECIAL** → Bulky **or** heavy  
- **REJECTED** → Both bulky **and** heavy  

---

## 📝 Function Signature

```python
def sort(width, height, length, mass):
    """
    Decide which stack a package should go into 
    based on its dimensions and mass.
    """
