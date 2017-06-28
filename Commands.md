## 00-09:
  * **Numeric, Symbolic, Graphic, String:**
    * Numeric constants 0 through 9. 
## 0A-0F:
  * "New-line"-type characters, respectively:
    * Numeric, numeric w/ stack collapse
    * Symbolic
    * Graphic
    * String, w/ string stack collapse
## 10-13:
  * Recent stack items
## 14:
  * push table (what is being evaluated but not pushed) to stack
    * i.e., `10 23` would push `10`, then `23`, not `1023`.
## 14-49:
  * **Numeric, Graphic:**
    * Various functions (to be continued)
  * **Symbolic**
    * `X`, `Y`, `T`, `R`, `θ` reserved, for graphing purposes
    * All functions that don't apply in symbolic mode should be grouped, as to be available for symbolic manipulation