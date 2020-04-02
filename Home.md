import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;

// 24点游戏 ，若四张牌为A、5、8、J，则可以这么计算5+J+(A*8)=24。
public class Scanner_Count24_V2 {

    static HashMap<String, Integer> strMap = new HashMap<String, Integer>() {
        {
            put("A", 1);
            put("2", 2);
            put("3", 3);
            put("4", 4);
            put("5", 5);
            put("6", 6);
            put("7", 7);
            put("8", 8);
            put("9", 9);
            put("T", 10);
            put("J", 11);
            put("Q", 12);
            put("K", 13);
        }
    };

    static HashMap<Integer, String> intMap = new HashMap<Integer, String>() {
        {
            put(1, "A");
            put(2, "2");
            put(3, "3");
            put(4, "4");
            put(5, "5");
            put(6, "6");
            put(7, "7");
            put(8, "8");
            put(9, "9");
            put(10, "T");
            put(11, "J");
            put(12, "Q");
            put(13, "K");

        }
    };

    public static void main(String[] args) throws Exception {
        List<String> list = new ArrayList<>();

        // 判断从键盘输入的四个数，能够构成24点 ， // T J Q K 分别代表 10 11 12 13 ； A代表1
        list.add("A");
        list.add("2");
        list.add("3");
        list.add("4");

        boolean flag = calc(list);
        if (flag) {
            System.out.println("Yes");
        } else {
            System.out.println("No");
        }
    }

    private static boolean calc(List<String> list) {

        boolean flag = false;

        int n = list.size();
        if (n == 1) {
            if (convertToInt(list.get(0)) == 24 || convertToInt(list.get(0)) == -24) {
                System.out.println("-------n=1--------" + list);
                flag = true;
            }
            return flag;

        } else {
            for (int i = 0; i < n; i++) {
                for (int j = i + 1; j < n; j++) {

                    int x = convertToInt(list.get(i));
                    int y = convertToInt(list.get(j));

                    int value1 = x * y;
                    int value2 = x;
                    if (y != 0) {
                        value2 = x / y;  // 这个地方有0，到底该怎么处理最好呢?
                    }
                    int value3 = x + y;
                    int value4 = x - y;

                    // 如果能走到这里来，说明 value1, value2, value3, value4 都不等于24
                    for (Integer value : Arrays.asList(value1, value2, value3, value4)) {
                        List<String> list1 = merge(list, value, x, y);
                        flag = calc(list1);
                        if (flag) {
                            // 最终从这里返回！
                            System.out.println(" finnaly list = " + list1);
                            return flag;
                        }
                    }
                }
            }
        }
        return flag;
    }

    private static List<String> merge(List<String> list, int value1, int v1x, int v1y) {
        List<String> list1 = new ArrayList<>();
        list1.addAll(list);
        list1.add(convertToStr(value1));
        list1.remove(convertToStr(v1x));
        list1.remove(convertToStr(v1y));
        return list1;
    }

    private static String convertToStr(int data) {
        if (data > 0 && data < 14) {
            return intMap.get(data);
        } else {
            return String.valueOf(data);
        }

    }

    private static Integer convertToInt(String data) {

        if (strMap.get(data) != null) {
            return strMap.get(data);
        } else {
            return Integer.parseInt(data);
        }
    }
}


/*

用户读取用户名和密码(密码不可见)
Console console = System.console();
console.readLine("user name");
console.readPassword("pass word;");

用正则表达式所订制的模式来对字符串进行匹配工作的类库包。其主要包含三个类:
Pattern类（编译）
Matcher类（解释与匹配）
PatternSyntaxException类（异常）

Java大数类的RoundingMode（舍入模式）

 */
import java.util.ArrayList;
import java.util.Scanner;

// 因数分解 , 分解成最基本的，多个数乘积;
// 24 = 2*2*2*3
public class Scanner_Factor {
    private static ArrayList<String> arrayList = new ArrayList<>();

    public static void main(String[] args) {

        int n = 100;
        f1(n, 2);
        String join = String.join("*", arrayList);
        System.out.println(n + "=" + join);
        arrayList.clear();

        f2(n);
    }

    // 方法1
    private static void f1(int n, int factor) {

        // 分解到n=1时，退出
        if (n == 1) {
            return;
        }
        int temp = n % factor;
        if (temp == 0) {
            arrayList.add(factor + "");
            f1(n / factor, factor);
        } else {
            f1(n, factor + 1);
        }
    }

    // 方法2
    private static void f2(int n) {
        StringBuilder res = new StringBuilder();
        int m = n;
        for (int i = 2; i <= m; i++) {
            while (m % i == 0) {
                res.append(i).append("*");
                m /= i;
            }
        }
        res.deleteCharAt(res.length() - 1);
        res.append("=").append(n);
        System.out.println(res);
    }
}
import java.util.ArrayList;
import java.util.Comparator;
import java.util.Iterator;
import java.util.PriorityQueue;
import java.util.Scanner;
/*
加油站
小伟要开车去一个与他家距离为 L(1 <= L <= 1000000) 个单位的地方旅行， 他从家里出发时车上有 P(1 <= P <= 1000000) 单位的汽油，
汽车每行驶 1 单位的路程要消耗 1 单位的汽油。 如果汽车在中途汽油耗尽就无法继续前行， 因而无法到达目的地。
在途中一共有 N(1 <= N <= 10000) 个加油站， 第 i 个加油站在距离终点 Ai(1 <= Ai <= L) 单位的地方，
最多给汽车加 Bi(1 <= Bi <= 100) 单位的汽油。 假设汽车的油箱容量无限大，
请问小伟能不能顺利到达目的地呢？如果可以，输出最少加油次数， 不可以则输出 -1。

PriorityQueue 默认是一个小顶堆，然而可以通过传入自定义的Comparator函数来实现大顶堆。如下代码：
1、先开到没油，2、从经过的加油站里加最大的油 3、继续开.

成功1:
4          // 途径加油站的总个数 4
4 4        // 下个加油站 距离终点4，可以加油 4
5 2        // 下个加油站 距离终点5，可以加油 2
11 5       // 下个加油站 距离终点11，可以加油 5
15 10      // 下个加油站 距离终点15，可以加油 10
25 10      // 最开始的地方， 距离终点25，有油 10

成功2：
4
4 4
5 2
11 5
15 5
25 10

失败3：
4
1 3
2 10
15 10
20 2
25 10

成功4：
5
10 15
13 5
16 8
21 6
22 5
25 10
 */

public class Scanner_Gas {

    // 按照油的多少进行排序，大顶堆
    private static PriorityQueue<Node> priorityQueue = new PriorityQueue(16, new Comparator<Node>() {
        @Override
        public int compare(Node o1, Node o2) {
            return o2.getGas() - o1.getGas();
        }
    });

    private static ArrayList<Node> arrayList = new ArrayList<>(16);

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int N = Integer.valueOf(in.nextLine()) + 1;
        while (N > 0) {
            N--;
            String line = in.nextLine();
            String[] split = line.split(" ");
            int distance = Integer.valueOf(split[0]);
            int gas = Integer.valueOf(split[1]);

            Node tempNode = new Node(distance, gas);
            arrayList.add(tempNode);
        }

        int count = oilingPolicyV2();
        System.out.println(count);
    }

    // 加油策略 (oiling Policy)， V2版优化了一些重复的动作。
    private static int oilingPolicyV2() {
        int count = 0;
        int index = arrayList.size() - 1;
        Node tempNode = arrayList.get(index);
        arrayList.remove(index);

        while (true) {
            if (tempNode.getDistance() <= tempNode.getGas()) {
                //System.out.println("ok , 不用再加油了，可以直接到达！");
                return count;
            }

            // 1.把沿途经历过的油先都放到----后备箱里(也叫带着油跑)
            int leftDistance = tempNode.getDistance() - tempNode.getGas();
            Iterator<Node> iterator = arrayList.iterator();
            while (iterator.hasNext()) {
                Node node = iterator.next();
                if (node.getDistance() >= leftDistance) {
                    priorityQueue.add(node);
                    // 删除以添加过的节点
                    iterator.remove(); // ArrayList遍历的同时删除还是用迭代器的比较好,其它的都会有问题.
                }
            }

            // 2.车上的油刚好耗光了，又没有后备油可以加，那么就不能到达目的地
            if (priorityQueue.isEmpty()) {
                //System.out.println("不能到达目的地");
                return -1;
            }

            // 3.车上的油刚好耗光了，从后备箱里挑一个最多的油先加上。
            Node node0 = priorityQueue.poll();
            int realDistance = tempNode.getDistance() - tempNode.getGas();
            int realGas = node0.getGas();
            Node node = new Node(realDistance, realGas);

            // 4.这作为一个新循环的开始
            tempNode = node;
            count++;

        }
    }
}

class Node {

    private int distance;
    private int gas;

    public Node(int distance, int gas) {
        this.distance = distance;
        this.gas = gas;
    }

    public int getDistance() {
        return distance;
    }

    public void setDistance(int distance) {
        this.distance = distance;
    }

    public int getGas() {
        return gas;
    }

    public void setGas(int gas) {
        this.gas = gas;
    }

    @Override
    public String toString() {
        return "Node{" +
                "distance=" + distance +
                ", gas=" + gas +
                '}';
    }
}
import java.util.HashMap;
import java.util.Scanner;
import java.util.Stack;

/*
实现一个正整数计算器 ， 要求:
1. ”+”、”-“、”*“、”/“、”%”(取余)、”^”(指数)、”(“、”)”
2. 约束: 输入的是数字为正整数
3. 输入确保没有非法表达式。

测试用例:
( 2 + 1 ) * 3
( 2 + 1 ) ^ 3
9+((3*2)+(3-1))/2
2*((402+2)*5)-7/2

 */
public class Scanner_HyperPC_V3 {
    private static Stack<Character> operatorStack = new Stack<Character>();

    private static Stack<String> postExpStack = new Stack<String>();

    // Java 中 HashMap 初始化时赋值
    private static HashMap<String, Integer> hashMap = new HashMap<String, Integer>() {
        {
            put("(", Integer.MIN_VALUE);
            put(")", Integer.MIN_VALUE);
            put("^", 3);
            put("*", 2);
            put("/", 2);
            put("%", 2);
            put("+", 1);
            put("-", 1);
        }
    };

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        while (scanner.hasNext()) {
            String line = scanner.nextLine();
            parseExpression(line);
        }
    }

    private static void parseExpression(String line) {
        int i = 0;
        while (i < line.length()) {
            char ch = line.charAt(i);
            if (ch == ' ') {
                i++;
                continue;
            }

            if (isOperator(ch)) { //是运算符
                dealOperator(ch);
                i++;
            } else { // 是数字
                i = dealNumber(line, i);
            }
        }

        while (!operatorStack.isEmpty()) {
            Character pop = operatorStack.pop();
            postExpStack.push(pop + "");
        }

        System.out.println("Post-Expression:" + postExpStack.toString());
        int result = parsePostExpression();
        System.out.println("finally result = " + result);

        operatorStack.clear();
        postExpStack.clear();
    }

    private static void dealOperator(char ch) {
        if (ch == '(') {
            operatorStack.push(ch);
        } else if (ch == ')') {
            dealWithLeft();
        } else {
            dealWithOtherChars(ch);
        }
    }

    private static int dealNumber(String line, int i) {

        StringBuilder stringBuilder = new StringBuilder();
        while (i < line.length()) {
            char ch = line.charAt(i);
            if (ch >= '0' && ch <= '9') {
                stringBuilder.append(ch);
                i++;
            } else {
                break;
            }
        }
        postExpStack.push(stringBuilder.toString());
        return i;
    }

    private static void dealWithLeft() {
        while (!operatorStack.isEmpty()) {
            Character character = operatorStack.pop();
            if (character == '(') {
                break;
            }
            postExpStack.push(character + "");
        }
    }

    private static void dealWithOtherChars(char ch) {

        // 5.1 如果发现 当前准备入栈的运算符的优先级  >  opertStack栈顶的运算符的优先级 , 则直接插入；
        // 5.2 如果发现 当前准备入栈的运算符的优先级  <= opertStack栈顶的运算符的优先级 , 则直接弹出，
        //     并把弹出的运算符插入到 后缀表达式中，重复5.2 直到满足5.1条件为止 ；才把该运算符插入；

        while (!operatorStack.isEmpty()) {
            Character peek = operatorStack.peek();
            if (getPriority(ch) > getPriority(peek)) {
                break;
            } else {
                Character pop = operatorStack.pop(); //5.2
                postExpStack.push(pop + "");
            }
        }

        // 1. 直接插入 ；2. 满足条件后才插入
        operatorStack.push(ch); // 5.1
        return;
    }

    private static int parsePostExpression() {

        Stack<Integer> integerStack = new Stack<>();

        for (String ch : postExpStack) {
            if (hashMap.containsKey(ch)) {
                int a = integerStack.pop();
                int b = integerStack.pop();
                char operator = ch.charAt(0);
                int c = 0;
                if (operator == '+') {
                    c = b + a;
                } else if (operator == '-') {
                    c = b - a;
                } else if (operator == '*') {
                    c = b * a;
                } else if (operator == '/') {
                    c = b / a;
                } else if (operator == '%') {
                    c = b % a;
                } else if (operator == '^') {
                    c = (int) Math.pow(b, a);
                } else {
                    System.out.println("Impossbile to Here ,operator=" + operator);
                }
                integerStack.push(c);
            } else {
                integerStack.push(Integer.valueOf(ch));
            }
        }

        return integerStack.pop();
    }

    private static boolean isOperator(char ch) {
        if (hashMap.containsKey(ch + "")) {
            return true;
        }
        return false;
    }

    private static int getPriority(char ch) {
        int level = 0;
        if (hashMap.containsKey(ch + "")) {
            level = hashMap.get(ch + "");
        } else {
            System.out.println("Impossible to Here! ch=" + ch);
        }

        return level;
    }
}

/*
后缀表达式计算结果规则：
从左到右遍历整个后缀表达式的每一个数字和字符，遇到符号就将处于该符号前的两个数字做当前符号的运算，
然后用结果代替原来的两个数字，一直到最终获得结果(栈顶元素即为结果)。例如,某后缀表达式如下所示:
9 3 2 * 3 1 - + 2 / + ；
9 6 3 1 - + 2 / + ；
9 6 2 + 2 / + ；
9 8 2 / + ；
9 4 + ；
13

1.插入符号的优先级大于栈顶元素的优先级，则插入;否则弹出栈顶元素直到满足条件为止 [乘除 大于 加减]。
2.左右括号()不参与优先级比较
3.数字直接插入到后缀表达式。
 */import java.util.ArrayList;
import java.util.Scanner;

/*
题目: 从输入的M个数中挑选出若干个数使他们的和等于T，如果存在则输出YES，不存在则输出NO.
输入1: (M T) ，例如输入7个数，如果能从7个数中挑选出几个数，只他们和等于15则输出YES ，例如 3+4=7，2+5=7，1+4+2=7.
7 15
1 4 3 4 5 2 7
输出1：YES

输入2:
4 38
20 24 24 44
输出2：NO

输入3:
9 81
8 37 29 19 35 49 9 34 8
输出3：YES

输入4:
8 81
8 37 29 19 35 49 9 34
输出4：YES
 */
public class Scanner_Mary_V1 {
    private static ArrayList<Node> arrayList = new ArrayList<>();

    private static class Node {
        int value;

        String des;

        public Node(int value, String des) {
            this.value = value;
            this.des = des;
        }
    }

    private static Node[] myNode = new Node[] {
        new Node(1, "a"),
        new Node(4, "b"),
        new Node(3, "c"),
        new Node(4, "d"),
        new Node(5, "e"),
        new Node(2, "f"),
        new Node(7, "g"),
    };

    public static void main(String[] args) {
        int M = 7;
        int Target = 15;
        int[] myArray = new int[] {1, 4, 3, 4, 5, 2, 7}; // length = M = 7

        myDfs(Target, myNode, 0);
    }

    private static void myDfs(int Target, Node[] myArray, int i) {
        if (Target == 0) {
            System.out.println("YES");
            for (Node in : arrayList) {
                System.out.println(in.value + " " + in.des); // 验证了没有重复，只是选择不同的4而已；
            }
            System.out.println();
            return;
        }

        if (Target < 0 || i > myArray.length - 1) {
            return;
        }

        Node temp = myArray[i];
        arrayList.add(myArray[i]);
        myDfs(Target - myArray[i].value, myArray, i + 1);
        arrayList.remove(temp);

        myDfs(Target, myArray, i + 1);

    }
}
public class Scanner_Mary_V2 {

    public static void main(String[] args) {
        int M = 7;
        int Target = 15;
        int[] myArray = new int[] {1, 4, 3, 4, 5, 2, 7}; // length = M = 7

        boolean flag = myDfs(Target, myArray, 0);
        if (flag == true) {
            System.out.println("YES");
        } else {
            System.out.println("NO");
        }
    }

    private static boolean myDfs(int Target, int[] myArray, int i) {
        if (Target == 0) {
            return true;
        }

        if (Target < 0 || i > myArray.length - 1) {
            return false;
        }

        boolean flag1 = myDfs(Target - myArray[i], myArray, i + 1);
        if (flag1 == true) {
            return true;
        }

        boolean flag2 = myDfs(Target, myArray, i + 1);
        if (flag2 == true) {
            return true;
        }

        return false;  // IDEA 提示: Value 'flag' is always 'false'
    }
}
import java.util.Scanner;
/*
也可以看成背包问题！
也可以看成背包问题！
也可以看成背包问题！

输入:
3 9
3 4 5
输出: YES

_______|_1___2____3____4_____5____6___7____8___9
3      | 0   0    3    3     3    3   3    3   3
3,4    | 0   0    3    4     4    4   7    7   7
3,4,5  | 0   0    3    4     5    5   7    7   9


 */

public class Scanner_Mary_V3 {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int M = scanner.nextInt();
        int C = scanner.nextInt();
        if (M < 1 || C < 1) {
            return;
        }

        int[] goods = new int[M + 1];
        for (int i = 1; i <= M; i++) {
            goods[i] = scanner.nextInt(); // goods[i] 是第i件物品的容量
            if (goods[i] <= 0) {
                return;
            }
        }

        // dp[M][C]从M件物品中挑选出若干件，装到容量为C的箱子所能获得最大价值。
        // 对任意一件物品而言，要么装，要么不装，只能是二选一。
        // dp[M][C] = max( dp[M-1][C] ,  dp[M-1][C-goods[i]] + goods[i])
        int dp3[][] = new int[M + 1][C + 1];
        for (int i = 1; i <= M; i++) {
            for (int j = 1; j <= C; j++) {
                if (j >= goods[i]) {
                    //  j >= goods[i], 当前容量为j装能下该物品i, 那么就有2种情况，选择和不选择，但只能二选一。
                    dp3[i][j] = Math.max(dp3[i - 1][j], dp3[i - 1][j - goods[i]] + goods[i]);
                } else {
                    // j < goods[i], 当前容量为j装不下该物品i，那么只能从剩下的(i-1)件物品中挑选。
                    dp3[i][j] = dp3[i - 1][j];
                }
            }
        }

        for (int i = 1; i <= M; i++) {
            for (int k = 1; k <= C; k++) {
                System.out.print(dp3[i][k] + " ");
            }
            System.out.println();
        }

        if (dp3[M][C] == C) {
            System.out.println("YES");
        } else {
            System.out.println("NO");
        }
    }
}

/*
而这大概也就是01背包和完全背包循环顺序不同的原因.
dp循环顺序对更新的影响(8.14测试)

完全背包----两个for循环的先后问题
https://blog.csdn.net/bujuan827/article/details/52176137

Java中跳出多层循环的各种方法
 */import java.util.Scanner;

// 10. 正则表达式匹配
/*

输入:
s = "abb"
p = ".*"
输出: true
解释:   '.' 匹配任意单个字符 ；'*' 匹配0个或多个前一个字符。

状态定义：f(x, y)是字符串s中[0, x-1]范围内的字符串能否匹配字符串p中[0, y -1]范围内的字符串。

https://www.jianshu.com/p/cf903dd5b79a
Leetcode高级挑战：正则表达式匹配

Leetcode 10 正则表达式匹配问题
https://www.jianshu.com/p/0f95918fece0

https://www.cnblogs.com/willaty/p/8134672.html
leetcode 10 正则表达式匹配

 */

public class Scanner_RegX {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String line = scanner.nextLine();
        String pattern = scanner.nextLine();
        System.out.println(isMatchV1(line, pattern));
        System.out.println(isMatchV2(line, pattern));
    }


    private static boolean isMatchV1(String str, String pattern) {

        // 任何一个字符空了，查看另外一个字符串是否为空。
        if (pattern.isEmpty()) {
            return str.isEmpty();
        }

        boolean firstMatch = false;
        if (!str.isEmpty() && !pattern.isEmpty()) {
            char c = str.charAt(0);
            char p1 = pattern.charAt(0);

            if (c == p1 || p1 == '.') {
                firstMatch = true;
            }
        }

        if (pattern.length() >= 2 && pattern.charAt(1) == '*') {
            // 1.前2个字符不要
            boolean flag1 = isMatchV1(str, pattern.substring(2));

            // 2.前2个字符必须要
            boolean flag2 = firstMatch && isMatchV1(str.substring(1), pattern);
            return flag1 || flag2;
        } else {
            //3.正常匹配(无特殊字符)
            boolean flag3 = firstMatch && isMatchV1(str.substring(1), pattern.substring(1));
            return flag3;
        }
    }


    private static boolean isMatchV2(String str, String pattern) {

        int sLen = str.length();
        int pLen = pattern.length();
        boolean[][] dp = new boolean[sLen + 1][pLen + 1];
        dp[0][0] = true;

        for (int j = 1; j <= pLen; j++) {
            if (j >= 2 && pattern.charAt(j - 1) == '*' && dp[0][j - 2]) {
                dp[0][j] = true;
            }
        }

        for (int i = 1; i <= sLen; i++) {
            for (int j = 1; j <= pLen; j++) {

                boolean firstMatch1 = false;
                char c = str.charAt(i - 1);
                char p1 = pattern.charAt(j - 1);
                if (c == p1 || p1 == '.') {
                    firstMatch1 = true;
                }

                boolean firstMatch2 = false;
                if (j - 2 >= 0) {
                    char p2 = pattern.charAt(j - 2);
                    if (c == p2 || p2 == '.') {
                        firstMatch2 = true;
                    }
                }

                if (pattern.charAt(j - 1) == '*') {
                    boolean flag1 = (j - 2 >= 0) && dp[i][j - 2];
                    boolean flag2 = firstMatch2 && dp[i - 1][j];
                    dp[i][j] = flag1 || flag2;
                } else {
                    dp[i][j] = firstMatch1 && dp[i - 1][j - 1];
                }
            }

        }

        return dp[sLen][pLen];
    }
}
import java.util.Scanner;


// leetcode 10 正则表达式匹配
public class Scanner_RegX_V2 {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String line = scanner.nextLine();
        String pattern = scanner.nextLine();
        f3(line,pattern);
    }

    private static boolean f3(String s, String p ){
        boolean[][] dp = new boolean[s.length()+1][p.length()+1];

        dp[0][0] = true;
        // 假设 s="aabyc" p="a*b.c"
        for (int i = 0; i < p.length(); i++) {
            if (p.charAt(i) == '*' && dp[0][i-1]) {
                dp[0][i+1] = true;
            }
        }

        for (int i = 0 ; i < s.length(); i++) {
            for (int j = 0; j < p.length(); j++) {
                if (p.charAt(j) == '.') {
                    // 该字符匹配成功，使用去掉1个字符的s子串和p子串的匹配结果，作为当前子串的匹配结果
                    dp[i+1][j+1] = dp[i][j];
                }

                if (p.charAt(j) == s.charAt(i)) {
                    // 该字符匹配成功，使用去掉1个字符的s子串和p子串的匹配结果，作为当前子串的匹配结果
                    dp[i+1][j+1] = dp[i][j];
                }

                //如果遇到 '*'
                if (p.charAt(j) == '*') {
                    //  ABD  和  ABC*D
                    // 如果该字符和p中上一个字符匹配失败，使用当前s子串和去掉2个字符的p子串的匹配结果，作为当前子串的匹配结果
                    if (p.charAt(j-1) != s.charAt(i) && p.charAt(j-1) != '.') {
                        dp[i+1][j+1] = dp[i+1][j-1];
                    } else {
                        dp[i+1][j+1] = (dp[i][j-1] || ( dp[i][j+1] )||   dp[i+1][j-1]) ;
                        //dp[i+1][j+1] = (dp[i+1][j] || dp[i][j+1] || dp[i+1][j-1]);
                        //             Sx=Px          S=Pxy            Sx = P
                    }
                }
            }
        }
        System.out.println(dp[s.length()][p.length()]);
       return (dp[s.length()][p.length()]);
    }
}
import java.util.BitSet;
import java.util.HashSet;
import java.util.Scanner;
import java.util.Set;


/*
求计算出出单身人的个数，出现重复的数字意味着是情侣，非重复的是数字是单身。
输入:
7
1 2 1 2 3 4 5
输出:
3

输入:
7
1 2 1 2 300 400 500
输出:
3
 */

public class Scanner_Single_V1 {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int N = Integer.valueOf(in.nextLine());
        String line = in.nextLine();
        String[] split = line.split("\\s+");

        f1(split);
        f2(N, split);

    }

    private static void f1(String[] split) {
        BitSet bits1 = new BitSet(1000000);
        for (int i = 0; i < split.length; i++) {
            int anInt = Integer.parseInt(split[i]);
            if (bits1.get(anInt)) {
                bits1.clear(anInt);
            } else {
                bits1.set(anInt);
            }
        }
        //  更简单的 bits1.flip(anInt); // 该翻转位的索引, 异或运算, 相同的数就设置成了false。
        System.out.println(bits1.cardinality());
    }

    private static void f2(int n, String[] split) {
        Set<String> set = new HashSet<>(n);
        for (int i = 0; i < n; i++) {
            // 如果不包含则添加，包含了则删除；
            if (!set.contains(split[i])) {
                set.add(split[i]);
            } else {
                set.remove(split[i]);
            }
        }
        System.out.println(set.size());
    }
}



/*
https://www.cnblogs.com/xujian2014/p/5491286.html
10000000
100000000
Java中BitSet的使用及详解
一个1G的空间，有 8*1024*1024*1024=8.58*10^9bit，也就是可以表示85亿个不同的数。
位图的实现(BitSet||BitMap) ， 在Java中，已经有成熟的BitMap的实现，那么就是BitSet。

BitSet 为啥要选择ADDRESS_BITS_PER_WORD=6？

void and(BitSet set)
对此目标位 set 和参数位 set 执行逻辑与操作。

void andNot(BitSet set)
清除此 BitSet 中所有的位，其相应的位在指定的 BitSet 中已设置。

void or(BitSet bitSet)
对此位 set 和位 set 参数执行逻辑或操作。

void xor(BitSet bitSet)
对此位 set 和位 set 参数执行逻辑异或操作。

int cardinality( )
返回此 BitSet 中设置为 true 的位数。

void clear( )
将此 BitSet 中的所有位设置为 false。

void clear(int value)
将索引指定处的位设置为 false。

void flip(int value)
将指定索引处的位设置为其当前值的补码。

void set(int value)
将指定索引处的位设置为 true。

boolean getNode(int value)
返回指定索引处的位值。

int size( )
返回此 BitSet 表示位值时实际使用空间的位数。

int length( )
返回此 BitSet 的"逻辑大小"：BitSet 中最高设置位的索引加 1。
 */import java.util.Arrays;

/*
题目: 给定 target，从数组中找出a,b,c 三个数，满足a+b=c=target 的所有组合。
 */
public class Scanner_Target {
    static int[] a = {-3, -1, -2, 2, 1, 3};
    static int target = 0;

    public static void main(String[] args) {

        Arrays.sort(a);
        for (int i = 0; i < a.length; i++) {
            System.out.print(a[i] + " ");
        }

        System.out.println("方法1:");
        f1(0, 1);
        System.out.println("方法2: 但是没有找全!");
        f2();
    }

    // 方法1:
    public static void f1(int stepA, int stepB) {
        // 这个地方查找，容易找到重复的数字
        int index = Arrays.binarySearch(a, target - a[stepA] - a[stepB]);
        if (index > 0) {
            System.out.println("find:" + a[stepA] + " " + a[stepB] + " " + a[index]);
        }

        if (stepB >= a.length - 1) {
            stepA = stepA + 1;
            stepB = stepA;
        }

        if (stepA >= a.length - 1) {
            System.out.println("game over!");
            return;
        }
        f1(stepA, stepB + 1);
    }

    // 方法2:
    public static void f2() {
        // 前提是数组a已经排好序了。
        for (int i = 0; i < a.length - 1; i++) {
            int mid = i + 1;
            int j = a.length - 1;
            while (mid < j) {
                if (a[i] + a[mid] + a[j] < target) {
                    mid++;
                } else if (a[i] + a[mid] + a[j] > target) {
                    j--;
                } else {
                    // 说明找到了！
                    System.out.println("find it:" + a[i] + " " + a[mid] + " " + a[j]);
                    // 这一步很重要，在固定i条件下，可能还有其他(mid，j)的组合，也需要找到。
                    mid++;
                    j--;
                }
            }
        }
    }

}



/*
整数拆分  N=a[1]+a[2]+a[3]+…+a[m];  a[i]>0,1<=m<=N;
例如:
5=1+1+1+1+1
5=1+1+1+2
5=1+1+3
5=1+2+2
5=1+4
5=2+3
5=5
按照从左到右，从上到下都是递增的方式打印出来!
*/

public class Scanner_VerV1 {
    public static void main(String[] args) {
        int n = 10;
        System.out.println("方法1:");
        IntegerSplitV1(n, 1, "", n);
        System.out.println("方法2:");
        IntegerSplitV2(n, 1, n + "=");  // min = 3 从3开始

    }

    // 方法1 (DFS)
    private static void IntegerSplitV1(int input, int min, String result, int orginInput) {

        // 1.input 减到0
        if (input == 0) {
            System.out.println(orginInput + "=" + result.substring(1));
            return;
        }

        // 暗含不够减，即input<min，则直接返回

        // 2.够减掉min
        if (input >= min) {
            IntegerSplitV1(input - min, min, result + "+" + min, orginInput);
            IntegerSplitV1(input, min + 1, result, orginInput);
        }
    }

    // 方法2 (DFS).  min表示拆分后最小值是多少
    private static void IntegerSplitV2(int n, int min, String pre) {

        if (n == 0) {
            // 故意追加一个stop，目的是把最后一个加号(+)给替换掉
            String result = (pre + "stop").replace("+stop", "");
            System.out.println(result);
            return;
        }

        // 这里暗含，min>n 就直接退出。
        for (int i = min; i <= n; i++) {
            IntegerSplitV2(n - i, i, pre + i + "+");
        }
    }
}


/*
10按照从左到右，从上到下都是递增的方式打印出来!
10=1+1+1+1+1+1+1+1+1+1
10=1+1+1+1+1+1+1+1+2
10=1+1+1+1+1+1+1+3
10=1+1+1+1+1+1+2+2
10=1+1+1+1+1+1+4
10=1+1+1+1+1+2+3
10=1+1+1+1+1+5
10=1+1+1+1+2+2+2
10=1+1+1+1+2+4
10=1+1+1+1+3+3
10=1+1+1+1+6
10=1+1+1+2+2+3
10=1+1+1+2+5
10=1+1+1+3+4
10=1+1+1+7
10=1+1+2+2+2+2
10=1+1+2+2+4
10=1+1+2+3+3
10=1+1+2+6
10=1+1+3+5
10=1+1+4+4
10=1+1+8
10=1+2+2+2+3
10=1+2+2+5
10=1+2+3+4
10=1+2+7
10=1+3+3+3
10=1+3+6
10=1+4+5
10=1+9
10=2+2+2+2+2
10=2+2+2+4
10=2+2+3+3
10=2+2+6
10=2+3+5
10=2+4+4
10=2+8
10=3+3+4
10=3+7
10=4+6
10=5+5
10=10
 */

/*
整数拆分V2 : 将正数A拆分一系列正数的之和，最小的是A,最大的B ，列出所有可能，并计算总个数。
3+3+4
3+4+3
3+7
4+3+3
4+6
5+5
6+4
7+3
sum1=8
10=3+3+4
10=3+7
10=4+6
10=5+5
sum2=4
 */

public class Scanner_VerV2 {
    private static int MAX = 8;

    private static int MIN = 3;

    private static int sum = 0;

    public static void main(String[] args) {
        int n = 10;
        // 只计算出有多少种方法，不计算具体组合。

        // 方法1： 3+7 和 7+3看成是2种
        IntegerSplitV3(n, "");
        System.out.println("sum1=" + sum);

        // 方法2:  3+7 和 7+3看成是1种
        int all = IntegerSplitV4(n, MIN, "");
        System.out.println("sum2=" + all);

    }



    // 方法1:
    private static void IntegerSplitV3(int n, String pre) {

        if (n == 0) {
            // 故意追加一个stop，目的是把最后一个加号(+)给替换掉
            String result = (pre + "stop").replace("+stop", "");
            System.out.println(result);
            sum++;
        }

        // 这里暗含，n<min 就直接退出。
        if (n < MIN) {
            return;
        }

        // for 循环 与入参没有关系！所以 3+7 和 7+3 看成是2种；
        for (int i = MIN; i <= MAX; i++) {
            IntegerSplitV3(n - i, pre + i + "+");
        }
    }

    // 方法2:
    private static int IntegerSplitV4(int n, int min, String pre) {

        if (n == 0) {
            // 故意追加一个stop，目的是把最后一个加号(+)给替换掉
            String result = (pre + "stop").replace("+stop", "");
            System.out.println("10=" + result);
            return 1;
        }

        if (n < min) {
            return 0;
        }

        int count = 0;
        // for 循环 与入参有关系！所以 3+7 和 7+3 看成是1种；
        for (int i = min; i <= MAX; i++) {
            count += IntegerSplitV4(n - i, i, pre + i + "+");
        }
        return count;
    }
}
// 将m个苹果放到n个盘子里的所有方法数目。
public class Scanner_VerV3_Apple {

    public static void main(String[] args) {

        int m = 10;
        int n = 5;
        int sum1 = f1(m, n);
        System.out.println("sum1=" + sum1);

        int[][] array = new int[m + 1][n + 1];
        f2(array, m, n);

    }

    // 方法1：
    private static int f1(int m, int n) {

        if (m == 0 || m == 1) {
            return 1;
        }

        if (n == 1) {
            return 1;
        }

        if (m < n) {
            return f1(m, m);
        } else {
            int a = f1(m - n, n);
            int b = f1(m, n - 1);
            return a + b;
        }
    }

    static private void f2(int[][] array, int m, int n) {

        //1. 1个苹果放到n个盘子里的所有情况。
        for (int i = 1; i <= n; i++) {
            array[0][i] = 1;
            array[1][i] = 1;
        }

        //2. m个苹果放到1个盘子里的所有情况。
        for (int i = 0; i <= m; i++) {
            array[i][1] = 1;
        }

        //3. 只要盘子数为0，就设置为0
        for (int i = 0; i <= m; i++) {
            array[i][0] = 0;
        }

        //4. m个苹果
        for (int i = 1; i <= m; i++) {
            // n个盘子
            for (int j = 1; j <= n; j++) {
                if (i < j) {
                    array[i][j] = array[i][i];
                } else {
                    array[i][j] = array[i - j][j] + array[i][j - 1];
                }
            }
        }

        System.out.println("sum2=" + array[m][n]);
        for (int i = 0; i <= m; i++) {
            for (int j = 0; j <= n; j++) {
                System.out.print(array[i][j] + "  ");
            }
            System.out.println();
        }
    }

}

/*
将m个苹果放到n个盘子里的所有方法数目。
注意: 允许有若干盘子为空, 也就是说可以将要所有苹果放到1个盘子里，剩下所有盘子全被为空。

令f(m,n) 是将m个苹果放到n个盘子里的方法数目。
第1.先将m个苹果向n个盘子里都放一个，则是将剩下(m-n)个苹果放到n个盘子里的方法数目是f(m-n ，n)
    该命题1成立是: a[i]>=1 &&  a[j]>=1 && a[k]>=1 ,显然都满足。
第2.对命题1的取反就是命题2， 成立条件是 : a[i]<1 || a[i]<1 || a[k]<1 ; 当至少有一个盘子为空时，命题2成立。
    那么至少有一个盘子为空方法数目是f(m,n-1) ,把m个苹果放到(n-1)个盘子里的方法数目。

第3.由于命题1和命题2是互补的，所以命题1的方法数目加上命题2的方法数目就是原命题的方法数目，即:
f(m,n) = f(m-n,n) + f(m,n-1)

显然m=0时，f(0,n) = 1
显然m=1时，f(1,n) = 1
显然n=1时，f(m,1) = 1
显然m<n时，必然会有n-m个盘子为空，所以 f(m,n) = f(m,m)



我的疑问?
1.令f(m,n) 是将m个苹果放到n个盘子里的方法数目。 任意一个盘子里放苹果是一个可能，不放也是一种可能。
2.假设向第M个盘子里放苹果则:
  假设向第M个盘子里放苹果则 放1个苹果 : f(m-1,n)
  假设向第M个盘子里放苹果则 放2个苹果 : f(m-2,n)
  假设向第M个盘子里放苹果则 放3个苹果 : f(m-3,n) ....
  假设向第M个盘子里放苹果则 放m个苹果 : f(m-m,n)
  这样存在的问题是， f(m-1,n) 会包含 f(m-2,n) ，f(m-3,n)；所以存在问题。

3.假设不向第M个盘子里放苹果则:  f(m,n-1)
f(m,n) = f(m-1,n) + f(m,n-1) ; 这两个选项都是结果的一部分；而01背包问题则是二选一max()；

牛顿的<自然哲学的数学原理>
M-M实验

m>n时,按是否有空盘子 分2种情况：
    a.假设至少一个盘子空着，相当于f(m,n)=f(m,n-1)
    b.所有的盘子都有苹果，假设每个盘子可以先放一个，问题就变成：m-n个苹果放到n个盘子，即f(m,n)=f(m-n,n)
    总的放法为二者之和， f(m,n)=f(m,n-1)+f(m-n,n)


延申问题:
有m个盒子 (盒子与盒子之间是不同的)，n个球(球与球之间是完全相同的)，要求每个盒子里至少放k个球，共有多少种不同的方法？
去掉必放的 m*k 个球，题目转换成计算将 n-m*k 个球放进m个箱子有多少种方法（球同盒不同，允许空箱）。

*/
import java.util.ArrayList;

public class Scanner_VerV4 {

    static private ArrayList<Integer> arrayList = new ArrayList<>();

    public static void main(String[] args) {
        int m = 10;
        f2(m, 1);
    }

    // 方法2: 第二个参数begin，保证了有序
    private static void f2(int m, int begin) {
        if (m <= 0) {
            for (Integer temp : arrayList) {
                System.out.print(temp + "  ");
            }
            System.out.println(" ");
            return;
        }

        for (int i = begin; i <= m; i++) {
            Integer temp = i;
            arrayList.add(temp);
            f2(m - i, i);
            arrayList.remove(temp);
        }
    }
}import java.util.ArrayList;
import java.util.Scanner;


/*
Word Maze 是一个网络小游戏。查找矩阵种查找指定的单词是否存在。

输入样例 1
5 5         // 输入 5行5列
SOLO        // 待查找的单词
CPUCY       // Word Maze 矩阵
EKLQH
CRSOL
EKLQO
PGRBC
输出样例 1
YES

输入样例 2
5 5
love
asdfg
erilt
rhuov
treye
poieu
输出样例 2
YES

输入样例 3
2 4
love
asdf
eril
输出样例 3
NO
 */

public class Scanner_WordMaze_V2 {
    static class Point {
        public int x;
        public int y;

        public Point(int x, int y) {
            this.x = x;
            this.y = y;
        }
    }

    // 4 个方向
    static Point[] point = {new Point(1, 0), new Point(0, 1), new Point(-1, 0), new Point(0, -1)};
    static int M = 0;
    static int N = 0;
    static boolean[][] visited = null;
    static ArrayList<Character> myList = new ArrayList<>();

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        String str1 = scanner.nextLine();
        String str2 = scanner.nextLine();

        // 数组矩阵: 水平方向是行(X轴) ，竖直方向是Y轴 , 坐标(x，y)
        String[] split = str1.split(" ");
        M = Integer.parseInt(split[0]);
        N = Integer.parseInt(split[1]);
        String[] maze = new String[M];//指定数组长度
        visited = new boolean[M][N];

        for (int i = 0; i < M; i++) {
            String str3 = scanner.nextLine();
            maze[i] = str3;
        }

        int index = 1;
        boolean flag = false;
        breakFor:
        for (int j = 0; j < M; j++) {
            for (int i = 0; i < N; i++) {
                // vip: 从第一个字母匹配的地方开始查找
                if (maze[j].charAt(i) == str2.charAt(0)) {  // 坐标容易出错！
                    flag = DFS(i, j, maze, str2, index);
                    if (flag) {
                        System.out.println("YES");
                        break breakFor;
                    }
                }
            }
        }

        if (flag == false) {
            System.out.println("NO");
        }

    }

    public static boolean DFS(int x, int y, String[] maze, String str2, int index) {

        if (index == str2.length()) {
            return true;
        }
        for (int i = 0; i < 4; i++) {

            int tx = x + point[i].x;
            int ty = y + point[i].y;

            if ((tx < 0 || tx > N - 1) || (ty < 0 || ty > M - 1)) {
                continue;
            }

            if (visited[ty][tx]) {
                continue;
            }

            Character character = maze[ty].charAt(tx);
            if (str2.charAt(index) != character.charValue()) {
                continue;
            }

            visited[ty][tx] = true;
            boolean flag = DFS(tx, ty, maze, str2, index + 1);
            visited[ty][tx] = false;
            if (flag) {
                return true;
            }
        }
        return false;
    }
}
import java.util.Scanner;

/*

从(0,0)到(5,6), 注意: .意味着可以走，*意味着不能走，如果能走，输出路径，如果不能走，输出no。
.....*
.***..
....*.
*.*.*.
.*....
 */
public class Scanner_WordMaze_V3 {

    // 4 个方向
    static int[] moveRow = {0, 1, 0, -1}; //行

    static int[] moveCol = {1, 0, -1, 0};// 列，用0和1代表4个方向，类似于枚举类。

    static boolean[][] visited = new boolean[100][100];

    static int pathCount = 0;

    public static void main(String[] args) {
        int M = 5;
        int N = 6;
        String[] maze = new String[] {
            ".....*", ".***..", "....*.", "*.*.*.", ".*....",
        };

        // 起始位置
        int beginX = 0;
        int beginY = 0;
        visited[beginX][beginY] = true;
        TreeNode rootTree = new TreeNode(beginX, beginY);
        rootTree.setParent(null);
        DFS(beginX, beginY, maze, M, N, rootTree);

    }

    // 输出迷宫的所有路径
    public static void DFS(int x, int y, String[] maze, int M, int N, TreeNode rootTree) {
        if (x == N - 1 && y == M - 1) {

            // 添加上最后一个节点的信息，方便统一打印路径信息。
            TreeNode treeNode = new TreeNode(x, y);
            treeNode.setParent(rootTree);
            pathCount++;
            System.out.println("path " + pathCount + ":");
            // 回溯所有路径信息:
            while (treeNode.getParent() != null) {
                treeNode = treeNode.getParent();
                System.out.println(treeNode.getY() + " " + treeNode.getX());
            }
            return;
        }

        for (int i = 0; i < 4; i++) {
            int tx = x + moveCol[i];
            int ty = y + moveRow[i];

            if ((tx < 0 || tx > N - 1) || (ty < 0 || ty > M - 1)) { // 越界了。
                continue;
            }

            if (maze[ty].charAt(tx) == '*') { // 此路不通。
                continue;
            }

            if (visited[tx][ty]) { // 这个节点已遍历过/
                continue;
            }

            visited[tx][ty] = true;
            TreeNode treeNode = new TreeNode(tx, ty);
            treeNode.setParent(rootTree); // 记录它的父节点
            DFS(tx, ty, maze, M, N, treeNode);
            treeNode.setParent(null); // 这里其实可以不要，自动就会冲刷掉
            visited[tx][ty] = false;
        }
    }
}

class TreeNode {
    private int x;

    private int y;

    private TreeNode parent;

    public TreeNode(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int getX() {
        return x;
    }

    public int getY() {
        return y;
    }

    public TreeNode getParent() {
        return parent;
    }

    public void setParent(TreeNode parent) {
        this.parent = parent;
    }
}