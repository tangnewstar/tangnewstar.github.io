# 数组前 k 个高频元素

下面使用优先队列（Priority Queue）实现找出数组中前 k 个高频元素。核心思路是先用哈希表统计元素频率，再利用优先队列（最小堆）筛选出频率最高的 k 个元素。

1. **算法步骤**：
    - **步骤 1**：使用哈希表（`HashMap`）统计数组中每个元素出现的频率，键为元素值，值为出现次数。
    - **步骤 2**：使用优先队列（最小堆）存储频率最高的 k 个元素。通过自定义比较器，使队列按元素频率升序排列。当队列大小超过 k 时，移除频率最小的元素，确保队列中始终是当前频率最高的 k 个元素。
    - **步骤 3**：从优先队列中提取结果，由于最小堆的特性，结果需要逆序排列后返回。
2. **时间复杂度**：
    - 统计频率：O(n)，n 为数组长度
    - 优先队列操作：每个元素入队和出队的时间复杂度为 O(log k)，总共有 n 个元素，因此为 O(n log k)
    - 整体时间复杂度：O(n log k)
3. **空间复杂度**：
    - 哈希表存储频率：O(n)
    - 优先队列存储 k 个元素：O(k)
    - 整体空间复杂度：O(n)

```java
import java.util.*;

public class TopKFrequentElements {
    public int[] topKFrequent(int[] nums, int k) {
        // 1. 使用哈希表统计每个元素的出现频率
        Map<Integer, Integer> frequencyMap = new HashMap<>();
        for (int num : nums) {
            frequencyMap.put(num, frequencyMap.getOrDefault(num, 0) + 1);
        }
        
        // 2. 使用优先队列（最小堆）来存储频率最高的k个元素
        // 队列中的元素按照频率从小到大排序，保持队列大小不超过k
        PriorityQueue<Map.Entry<Integer, Integer>> pq = new PriorityQueue<>(
            (a, b) -> a.getValue() - b.getValue() // 比较器：按频率升序排列
        );
        
        for (Map.Entry<Integer, Integer> entry : frequencyMap.entrySet()) {
            pq.offer(entry);
            // 如果队列大小超过k，移除频率最小的元素
            if (pq.size() > k) {
                pq.poll();
            }
        }
        
        // 3. 从优先队列中提取结果
        int[] result = new int[k];
        for (int i = k - 1; i >= 0; i--) {
            result[i] = pq.poll().getKey();
        }
        
        return result;
    }
    
    // 测试方法
    public static void main(String[] args) {
        TopKFrequentElements solution = new TopKFrequentElements();
        
        // 测试用例1
        int[] nums1 = {1, 1, 1, 2, 2, 3};
        int k1 = 2;
        int[] result1 = solution.topKFrequent(nums1, k1);
        System.out.println("测试用例1结果: " + Arrays.toString(result1)); // 预期 [1, 2] 或 [2, 1]
        
        // 测试用例2
        int[] nums2 = {1};
        int k2 = 1;
        int[] result2 = solution.topKFrequent(nums2, k2);
        System.out.println("测试用例2结果: " + Arrays.toString(result2)); // 预期 [1]
        
        // 测试用例3
        int[] nums3 = {4, 1, -1, 2, -1, 2, 3};
        int k3 = 2;
        int[] result3 = solution.topKFrequent(nums3, k3);
        System.out.println("测试用例3结果: " + Arrays.toString(result3)); // 预期 [-1, 2] 或 [2, -1]
    }
}
```
