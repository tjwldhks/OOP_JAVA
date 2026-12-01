
<details>
<summary>homework1</summary>

```java
public static void main(String[] args) {
for(int i=10; i>=1; i--) {
	for(int j = 0; j<i; j++) {
		System.out.print("#");
	}
	System.out.println("");
}
System.out.print("");

for(int i=1; i<=10; i++) {
	for(int j = 0; j<10 - i; j++) {
		System.out.print("");
	}
	for(int j = 0; j < i; j++) {
		System.out.print("#");
	}
	System.out.println("");
}
System.out.println("");

for(int i=10; i>=1; i--) {
	for(int j = 0; j<10 - i; j++) {
		System.out.print("");
	}
	for(int j = 0; j < i; j++) {
		System.out.print("#");
	}
	System.out.println("");
	}
}
```
![homework1 결과](./images/homework1.png)
</details>

<details>
<summary>homework2</summary>

```java
public static void main(String[] args) {
		int n = 20;
		long[] fib = new long[n];
		fib[0] = 1;
		fib[1] = 1;
		for (int i = 2; i < n; i++) {
			fib[i] = fib[i - 1]+ fib[i - 2];
		}
		
		for (int i = 0; i < n; i++) {
			System.out.print(fib[i]);
			if(i != n -1) {
				System.out.print("");
			}
		}
		System.out.println();
	}
```
![Alt homework11](./images/homework2.png)
</details>

<details>
<summary>homework3</summary>

```java
	public static void main(String[]args) {
		int n = 22;
		long[]a = new long[n];
		a[0] = 1;
		a[1] = 1;
		
		for (int i = 2; i<n; i++) {
			a[i] = a[i-1]+ a[i-2];
		}
		
		for (int i = 1; i<= 20; i++) {
			double ratio = (double) a[i+1]/ a[i];
			System.out.println(a[i+1]+"/"+a[i]+"="+ratio);
		}
```
![Alt homework11](./images/homework3.png)
</details>

<details>
<summary>homework4</summary>

```java
	public static void main(String[]args) {
		for (int dan = 1; dan <=9; dan++) {
			for(int i = 1; i<=9; i++) {
				System.out.printf("%-8s", i +"*"+ dan +"="+(i * dan)+" ");
			}
			System.out.println();
		}
	}
```
![Alt homework11](./images/homework4.png)
</details>

<details>
<summary>homework5</summary>

```java
	public static void main(String[]args){
		int i, n=100, sign=1;
		double sum=0;
		
		for (i=0; i<n; i++) {
			sum +=sign*1./((2.*i+1.)*Math.pow(3.,i));
			sign *=-1;
			}
		
		System.out.println(sum*Math.sqrt(12));
	}
```
![Alt homework11](./images/homework5.png)
</details>

<details>
<summary>homework6</summary>

```java
	public static  void main(String[]args) {
		int i,j,n=7;
		int binomial[][] = new int [n][n];
		
		for (i=0; i<n;i++) {
			binomial[i][0]=binomial[i][i]=1;
	}
		for (i=2; i<n; i++) {
			for(j=1; j<i;j++) {
				binomial[i][j]=binomial[i-1][j-1]+binomial[i-1][j];
			}
		}
		
		printArray(n, binomial);
		printExpansion(2, binomial);
		printExpansion(3, binomial);
		printExpansion(4, binomial);
	}
	static void printArray(int n, int binomial[][]) {
		int i,j;
		for(i=0;i<n;i++) {
			for (j=0;j<=i; j++){
				System.out.print(binomial[i][j]+" ");
			}
			System.out.println();
		}
	}
	static void printExpansion(int n, int binomial[][]) {
		int k;
		System.out.print("(a+b)^" + n + "=");
		for(k=0;k<=n;k++) {
			if (binomial[n][k]!=1) {
				System.out.print(binomial[n][k]);
			}
			if(n-k==1) {
				System.out.print("a");
			} else if (n-k>1) {
				System.out.print("a^"+(n-k));
			}
			if(k==1) {
				System.out.print("b");
			} else if (k>1) {
				System.out.print("b^"+k);
			}
			if(k<n) {
				System.out.print("+");
			}
		}
		System.out.println();
	}
```
![Alt homework11](./images/homework6.png)
</details>

<details>
<summary>homework7</summary>

```java
	public static void main(String[] args) {

		int data[] = new int[20];
		for (int i = 0; i < 20; i++)
			data[i] = (int) (Math.random() * 100);

		// 정렬 전 출력
		System.out.println("정렬 전");
		for (int i = 0; i < 20; i++)
			System.out.print(data[i] + " ");
		System.out.println();

		// 선택 정렬
		for (int i = 0; i < 19; i++) {
			int min = i; // 제일 작은 값의 위치

			for (int j = i + 1; j < 20; j++) {
				if (data[j] < data[min])
					min = j; // 더 작은 값을 찾으면 위치 바꾸기
			}

			// data[i]와 data[min] 바꾸기
			int temp = data[i];
			data[i] = data[min];
			data[min] = temp;
		}

		// 정렬 후 출력
		System.out.println("정렬 후");
		for (int i = 0; i < 20; i++)
			System.out.print(data[i] + " ");
		System.out.println();

	}
```
![Alt homework11](./images/homework7.png)
</details>

<details>
<summary>homework8</summary>

```java
	public static void main(String[] args) {

		int score[][] = new int[30][4];

		for (int i = 0; i < 30; i++) {
			for (int j = 0; j < 4; j++) {
				score[i][j] = (int) (Math.random() * 101);
			}
		}

		System.out.println("번호\t국어\t영어\t수학\t과학\t합계");

		// 학생별 점수,합계
		for (int i = 0; i < 30; i++) {
			int sum = 0; 

			System.out.print((i + 1) + "\t");
			for (int j = 0; j < 4; j++) {
				System.out.print(score[i][j] + "\t");
				sum = sum + score[i][j];
			}
			System.out.println(sum);
		}

	}
```
![Alt homework11](./images/homework8.png)
</details>

<details>
<summary>homework10</summary>

```java
	public static void main(String[] args) {
		int array_count, max_value, bin_size, display_scale, hist_size;

		if (args.length != 4) {
			return;
		}

		array_count = Integer.parseInt(args[0]);
		max_value = Integer.parseInt(args[1]);
		bin_size = Integer.parseInt(args[2]);
		display_scale = Integer.parseInt(args[3]);

		hist_size = (max_value + bin_size - 1) / bin_size;

		int[] arr = new int[array_count];
		int[] hist = new int[hist_size];

		// 0 ~ max_value-1 사이 난수 생성
		for (int i = 0; i < array_count; i++) {
			arr[i] = (int) (Math.random() * max_value);
		}

		// 생성된 데이터 출력 (10개마다 줄바꿈)
		for (int i = 0; i < array_count; i++) {
			System.out.printf("%3d ", arr[i]);
			if ((i + 1) % 10 == 0)
				System.out.println();
		}
		System.out.println();

		// 구간별 개수 세기
		for (int i = 0; i < array_count; i++) {
			hist[arr[i] / bin_size]++;
		}

		// 도수분포표 출력
		for (int i = 0; i < hist_size; i++) {
			int start = i * bin_size;
			int end = start + bin_size - 1;
			if (end > max_value - 1)
				end = max_value - 1;

			System.out.printf("%d~%d\t\t", start, end);

			int count = hist[i] / display_scale;
			for (int j = 0; j < count; j++) {
				System.out.print("#");
			}
			System.out.println();
		}
	}
```
![Alt homework11](./images/homework10-1.png)
</details>

<details>
<summary>homework11</summary>

```java
	public static void main(String[] args) {
		int array_count;
		if (args.length != 1) {
			return;
		}
		array_count = Integer.parseInt(args[0]);

		int[] arr = new int[array_count];
		for (int i = 0; i < array_count; i++) {
			arr[i] = (int) (Math.random() * 100) + 1;
		}

		// 생성된 데이터 출력 (10개마다 줄바꿈)
		for (int i = 0; i < array_count; i++) {
			System.out.printf("%3d ", arr[i]);
			if ((i + 1) % 10 == 0)
				System.out.println();
		}
		System.out.println();

		// 1. 산술평균: 전부 더한 값 / 개수
		double sum = 0;
		for (int i = 0; i < array_count; i++) {
			sum += arr[i];
		}
		double arithmetic = sum / array_count;

		// 2. 기하평균: (곱)^(1/n) 
		double logSum = 0;
		for (int i = 0; i < array_count; i++) {
			logSum += Math.log(arr[i]);
		}
		double geometric = Math.exp(logSum / array_count);

		// 3. 조화평균: n / (1/a1 + 1/a2 + ... )
		double invSum = 0;
		for (int i = 0; i < array_count; i++) {
			invSum += 1.0 / arr[i];
		}
		double harmonic = array_count / invSum;

		// 4. 중앙값: 정렬한 뒤 가운데 값
		int[] sorted = Arrays.copyOf(arr, array_count);
		Arrays.sort(sorted);
		double median;
		if (array_count % 2 == 1) {
			median = sorted[array_count / 2];
		} else {
			median = (sorted[array_count / 2 - 1] + sorted[array_count / 2]) / 2.0;
		}

		System.out.printf("arithmetic mean : %f\n", arithmetic);
		System.out.printf("geometric mean  : %f\n", geometric);
		System.out.printf("harmonic mean   : %f\n", harmonic);
		System.out.printf("median          : %f\n", median);
	}
```
![Alt homework11](./images/homework11.png)
</details>

<details>
<summary>homework13</summary>

```java
public static void main(String[] args) {
			Scanner scanner = new Scanner(System.in);

			while (true) {
				System.out.print("식 입력 > ");
				String input = scanner.nextLine().trim();

				if (input.equals("q"))
					break;

				String[] tokens = input.split(" +"); // 공백 여러 개여도 OK

				if (tokens.length < 3 || tokens.length > 7 || tokens.length % 2 == 0) {
					System.out.println("형식 오류: 숫자 연산자 숫자 (연산자는 3개 이내, 띄어쓰기 필수)");
					continue;
				}

				int opCount = tokens.length / 2;
				double[] nums = new double[opCount + 1];
				String[] ops = new String[opCount];

				// 숫자와 연산자 분리
				try {
					for (int i = 0; i <= opCount; i++) {
						nums[i] = Double.parseDouble(tokens[i * 2]);
					}
				} catch (NumberFormatException e) {
					System.out.println("형식 오류");
					continue;
				}

				boolean ok = true;
				for (int i = 0; i < opCount; i++) {
					ops[i] = tokens[i * 2 + 1];
					if (!(ops[i].equals("+") || ops[i].equals("-") || ops[i].equals("#") || ops[i].equals("/"))) {
						ok = false;
					}
				}
				if (!ok) {
					System.out.println("형식 오류: 연산자는 + - # /");
					continue;
				}

				// 1단계: # 와 / 먼저 계산
				double[] n = new double[4];
				String[] o = new String[3];
				int cnt = 0;
				n[0] = nums[0];
				boolean divZero = false;

				for (int i = 0; i < opCount; i++) {
					if (ops[i].equals("#")) {
						n[cnt] = n[cnt] * nums[i + 1];
					} else if (ops[i].equals("/")) {
						if (nums[i + 1] == 0) {
							divZero = true;
							break;
						}
						n[cnt] = n[cnt] / nums[i + 1];
					} else {
						o[cnt] = ops[i];
						cnt++;
						n[cnt] = nums[i + 1];
					}
				}

				if (divZero) {
					System.out.println("0으로 나눌 수 없음.");
					continue;
				}

				// 2단계: + 와 - 를 왼쪽부터 계산
				double result = n[0];
				for (int i = 0; i < cnt; i++) {
					if (o[i].equals("+"))
						result += n[i + 1];
					else
						result -= n[i + 1];
				}

				// 정수면 정수로, 아니면 소수로 출력
				if (result == (long) result)
					System.out.println(input + " = " + (long) result);
				else
					System.out.printf("%s = %.4f\n", input, result);
			}

			scanner.close();
		}
```
![Alt homework11](./images/homework13.png)
</details>

<details>
<summary>homework14</summary>

```java
public class homework14 {
	int num[];
	homework14(int num[]) {
		this.num = num;
	}

	double getTotal() {
		double sum = 0;
		for (int i = 0; i < num.length; i++) sum += num[i];
		return sum;
	}

	// 산술평균: 전부 더한 값 / 개수
	double getArithmaticMean() {
		return getTotal() / num.length;
	}

	// 조화평균: n / (1/a1 + 1/a2 + ...)
	double getHarmonicMean() {
		double invSum = 0;
		for (int i = 0; i < num.length; i++) invSum += 1.0 / num[i];
		return num.length / invSum;
	}

	// 기하평균: (a1 * a2 * ... * an)^(1/n) -> 오버플로 방지를 위해 log 사용
	double getGeometricMean() {
		double logSum = 0;
		for (int i = 0; i < num.length; i++) logSum += Math.log(num[i]);
		return Math.exp(logSum / num.length);
	}

	// 중앙값: 원본 순서를 유지하기 위해 복사본을 정렬해서 사용
	double getMedian() {
		homework14 copy = new homework14(num.clone());
		copy.sorting();
		int n = copy.num.length;
		if (n % 2 == 1) return copy.num[n / 2];
		return (copy.num[n / 2 - 1] + copy.num[n / 2]) / 2.0;
	}

	void sorting() {
		for (int i = 0; i < num.length - 1; i++) {
			int min = i;
			for (int j = i + 1; j < num.length; j++) {
				if (num[j] < num[min]) min = j;
			}
			int tmp = num[i];
			num[i] = num[min];
			num[min] = tmp;
		}
	}

	void drawHistogram(int start, int end, int binSize, int scale) {
		int binCount = (end - start) / binSize + 1;
		int count[] = new int[binCount];

		for (int i = 0; i < num.length; i++) {
			if (num[i] < start || num[i] > end) continue;
			int idx = (num[i] - start) / binSize;
			if (idx >= binCount) idx = binCount - 1;
			count[idx]++;
		}

		for (int b = 0; b < binCount; b++) {
			int lo = start + b * binSize;
			int hi = Math.min(lo + binSize - 1, end);
			System.out.printf("%3d-%3d : ", lo, hi);
			for (int k = 0; k < count[b] / scale; k++) System.out.print("#");
			System.out.printf(" (%d)\n", count[b]);
		}
	}

	void display() {
		System.out.printf("%3d :\n", num.length);
		for (int i = 0; i < num.length; i++) {
			System.out.printf("%3d ", num[i]);
			if ((i + 1) % 10 == 0) System.out.println();
		}
		System.out.println();
	}

	public static void main(String[] args) {
		if (args.length != 4) {
			return;
		}
		int arrayCount = Integer.parseInt(args[0]);
		int maxValue = Integer.parseInt(args[1]);
		int binSize = Integer.parseInt(args[2]);
		int scale = Integer.parseInt(args[3]);

		int data[] = new int[arrayCount];
		for (int i = 0; i < arrayCount; i++)
			data[i] = (int) (Math.random() * maxValue) + 1;

		homework14 obj = new homework14(data);
		System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
		System.out.printf("Geometric Mean  : %5.2f\n", obj.getGeometricMean());
		System.out.printf("Harmonic Mean   : %5.2f\n", obj.getHarmonicMean());
		System.out.printf("Median          : %5.2f\n", obj.getMedian());
		obj.drawHistogram(1, maxValue, binSize, scale);
	}
}
```
![Alt homework11](./images/homework14.png)
</details>	

<details>
<summary>homework15</summary>

```java
import random

SIZE = 4
COLORS = {2: "47;30", 4: "43;30", 8: "103;30", 16: "101;30", 32: "41;37", 64: "45;37",
          128: "44;37", 256: "46;30", 512: "42;30", 1024: "102;30", 2048: "105;30"}


def slide_left(row):
    tiles = [v for v in row if v != 0]
    result = []
    gained = 0
    i = 0
    while i < len(tiles):
        if i + 1 < len(tiles) and tiles[i] == tiles[i + 1]:
            result.append(tiles[i] * 2)
            gained += tiles[i] * 2
            i += 2
        else:
            result.append(tiles[i])
            i += 1
    result += [0] * (SIZE - len(result))
    return result, gained


def add_tile(board):
    empty = [(r, c) for r in range(SIZE) for c in range(SIZE) if board[r][c] == 0]
    if empty:
        r, c = random.choice(empty)
        board[r][c] = 4 if random.random() < 0.1 else 2


def move(board, d):
    old = [row[:] for row in board]
    total = 0
    if d in ("a", "d"):
        for r in range(SIZE):
            row = board[r][::-1] if d == "d" else board[r]
            row, g = slide_left(row)
            board[r] = row[::-1] if d == "d" else row
            total += g
    else:
        for c in range(SIZE):
            col = [board[r][c] for r in range(SIZE)]
            if d == "s":
                col = col[::-1]
            col, g = slide_left(col)
            if d == "s":
                col = col[::-1]
            for r in range(SIZE):
                board[r][c] = col[r]
            total += g
    return board != old, total


def can_move(board):
    for r in range(SIZE):
        for c in range(SIZE):
            if board[r][c] == 0:
                return True
            if c + 1 < SIZE and board[r][c] == board[r][c + 1]:
                return True
            if r + 1 < SIZE and board[r][c] == board[r + 1][c]:
                return True
    return False


def show(board, score):
    print("\nScore:", score)
    print("+------" * SIZE + "+")
    for row in board:
        line = "|"
        for v in row:
            text = str(v) if v else ""
            cell = text.center(6)
            if v:
                cell = "\033[" + COLORS.get(v, "40;37") + "m" + cell + "\033[0m"
            line += cell + "|"
        print(line)
        print("+------" * SIZE + "+")


board = [[0] * SIZE for _ in range(SIZE)]
score = 0
add_tile(board)
add_tile(board)

while True:
    show(board, score)
    if not can_move(board):
        print("Game over!")
        break
    key = input("w/a/s/d + Enter (q = quit): ").strip().lower()
    if key == "q":
        break
    if key in ("w", "a", "s", "d"):
        changed, gained = move(board, key)
        if changed:
            score += gained
            add_tile(board)



```
![Alt homework15](./images/homework15.png)
</details>	
