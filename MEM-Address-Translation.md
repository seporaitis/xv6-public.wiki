# Address Translation Overview

_Ref (Chapter 5, Intel 80386 Programmer's Reference Manual)_

The 80386 transforms logical addresses (i.e., addresses as viewed by
programmers) into physical address (i.e., actual addresses in physical
memory) in two steps:

1. Segment translation, in which a logical address (consisting of a
segment selector and segment offset) are converted to a linear
address.
2. Page translation, in which a linear address is converted to a
physical address. This step is optional, at the discretion of
systems-software designers.

These translations are performed in a way that is not visible to
applications programmers.

```
         15            0    31                                    0
LOGICAL  +-------------+    +-------------------------------------+
ADDRESS  |   SELECTOR  |    |                OFFSET               |
         +-------------+    +-------------------------------------+
                                    |
                                    v
                +---------------------------------------+
                |          SEGMENT TRANSLATION          |
                +---------------------------------------+
                                    |
                                +--------+       PAGING ENABLED
                                |  PG ?  |------------------------+
                                +--------+                        |
                                    |                             |
               31            PAGING v DISABLED       0            |
LINEAR         +-----------+------------+------------+            |
ADDRESS        |    DIR    |    PAGE    |    OFFSET  |            |
               +-----------+------------+------------+            |
                                    |                             |
                                    v                             |
               +-------------------------------------+            |
               |          PAGE TRANSLATION           |            |
               +-------------------------------------+            |
                                    |                             |
                                    |<----------------------------+
                                    v
PHYSICAL       +-------------------------------------+
ADDRESS        |                                     |
               +-------------------------------------+

```
