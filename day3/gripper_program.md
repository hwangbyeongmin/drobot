# Gripper Program

  

## CUP_Grip

## #0 : Grasp

- Input -> DI :10, Output -> RG2-0 Width 80mm, 10 N, DO -> 10

### #1 : Release

- Input -> DI :01, Output -> RG2-0 Width 100mm, 10 N, DO -> 01

---

## Grip

## #0 : Grasp

* Input -> DI :10 & RG2-0 Width>=40mm, Output -> RG2-0 Width 80mm, 10 N, DO -> 10

### #1 : Release

* Input -> DI :01 & RG2-0 Width<=40mm, Output -> RG2-0 Width 100mm, 10 N, DO -> 01
















