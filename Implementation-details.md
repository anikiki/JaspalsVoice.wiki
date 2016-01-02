# How did I do it?

**1. Keyboard**

I used a HashMap to connect each key the user taps to the letters / numbers / symbols it can display:

      1 -> ".,-?!'@:;/()1"
      2 -> "ABC2"
      3 -> "DEF3"
      4 -> "GHI4"
      5 -> "JKL5"
      6 -> "MNO6"
      7 -> "PQRS7"
      8 -> "TUV8"
      9 -> "WXYZ9"
      0 -> " 0"

As you may remember from using an old phone, in order to type **HELLO** you have to tap **4433555(wait)555666**, where **44** is **H**, **33** is **E**, **555** is **L** and **666** is **O**. You have to wait after tapping **"5"** key the first three times in order to signal that you want **L** to be displayed and you intend to tap again the **"5"** key to display another letter.

Two things are important here:
* you have to display different characters using the same key
* you have to wait to signal that you found the character you want to display while iterating through all characters associated with one key

 
**2. Text suggestions**