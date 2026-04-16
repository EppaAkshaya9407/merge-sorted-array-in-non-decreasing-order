# merge-sorted-array-in-non-decreasing-order
m = int(input("Enter number of elements in list1: "))
nums1 = list(map(int,input("Enter elements of list1: ").split()))
n = int(input("Enter number of elements in list2: "))
nums2 = list(map(int,input("Enter elements of list2: ").split()))
nums1 += [0] * n
p = m - 1
q = n - 1
r = m + n - 1
while p >= 0 and q >= 0:
    if nums1[p] > nums2[q]:
        nums1[r] = nums1[p]
        p -= 1
    else:
        nums1[r] = nums2[q]
        q -= 1
    r -= 1
while q >= 0:
    nums1[r] = nums2[q]
    q -= 1
    r -= 1
print("Merged arrayis ", nums1)
