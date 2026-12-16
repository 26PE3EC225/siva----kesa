 siva----kesa


int longestSubarray(int* nums, int numsSize) {
    if (numsSize <= 2) return numsSize;

    int* left = (int*)malloc(numsSize * sizeof(int));
    int* right = (int*)malloc(numsSize * sizeof(int));

    left[0] = 1;
    for (int i = 1; i < numsSize; i++) {
        if (nums[i] >= nums[i - 1]) {
            left[i] = left[i - 1] + 1;
        } else {
            left[i] = 1;
        }
    }

    right[numsSize - 1] = 1;
    for (int i = numsSize - 2; i >= 0; i--) {
        if (nums[i] <= nums[i + 1]) {
            right[i] = right[i + 1] + 1;
        } else {
            right[i] = 1;
        }
    }

    int max_len = 0;
    for (int i = 0; i < numsSize; i++) {
        if (left[i] > max_len) max_len = left[i];
        if (right[i] > max_len) max_len = right[i];
    }

    for (int i = 1; i < numsSize - 1; i++) {
        int current = 1;
        if (nums[i + 1] >= nums[i - 1]) {
            current = left[i - 1] + right[i + 1] + 1;
        } else {
            int opt1 = left[i - 1] + 1;
            int opt2 = right[i + 1] + 1;
            current = opt1 > opt2 ? opt1 : opt2;
        }
        if (current > max_len) {
            max_len = current;
        }
    }

    if (numsSize > 1) {
        if (left[numsSize - 2] + 1 > max_len) max_len = left[numsSize - 2] + 1;
        if (right[1] + 1 > max_len) max_len = right[1] + 1;
    }

    free(left);
    free(right);

    return max_len > numsSize ? numsSize : max_len;
}