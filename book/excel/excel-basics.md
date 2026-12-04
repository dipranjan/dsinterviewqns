---
description: "Review Excel fundamentals for data interviews: cell referencing, logical formulas, text functions, filtering, sorting, and practical spreadsheet problems."
---

# Excel Basics

Excel remains a staple tool for quick exploratory analysis, financial modeling, and take-home business assessments. This chapter reviews foundational spreadsheet concepts, lookup formulas, and hands-on interview problems.

<figure><img src="../.gitbook/assets/image1 (4).png" alt="Excel Basics diagram in Excel Basics"><figcaption></figcaption></figure>

***

## Questions

<details>

<summary>Find Revenue</summary>

From the source below can you find the Revenue the specified account?

<img src="../.gitbook/assets/image2 (6).png" alt="Excel Basics illustration" data-size="original">

**Answer**

This can be solved with a simple VLOOKUP

```
=VLOOKUP(F3,B2:D12,3,FALSE)
```

</details>

<details>

<summary>Find Customer Number</summary>

From the source below can you find the Customer Number corresponding to the Account Name?

![Excel Basics - Questions: image3 (1](<../.gitbook/assets/image3 (1).png>)

**Answer**

VLOOKUP won't work as Customer Num is to the LEFT of the Account Name. We need INDEX MATCH [📖Explanation](https://exceljet.net/index-and-match)

```
=INDEX(A2:D12,MATCH(F7,B2:B12),1)
```

</details>

<details>

<summary>Total Revenue</summary>

From the source below can you find the total revenue per sales rep? ![Excel Basics illustration](../.gitbook/assets/image4.png)

**Answer**

This can be solved with a simple SUMIF. For the first row the answer is given below. It will be similar for other rows.

```
=SUMIF(C3:C12,"="&F11,D3:D12)
```

</details>
