# CR3 Register

## What is the structure of CR3 register?

```
              31(63)                                                   12 11                5  4  3  2     0
             -------------------------------------------------------------------------------------------------
             |                                                           |                    |P |P |        |
             |             Page-Directory Base                           |         0          |C |W |   0    |
             |                                                           |                    |D |T |        |
             |                                                           |                    |  |  |        |
             -------------------------------------------------------------------------------------------------

```

- **PCD (bit 4) - Page-level Cache Disable** - controls the memory type
  used to access the first paging structure of the current
  paging-structure hierarchy. This bit is not used if paging is
  disabled.
- **PWT (bit 3) - Page-level Write-Through** - controls the memory type
  used to access the first paging structure of the current
  paging-structure hierarchy. This bit is not used if paging is
  disabled.
