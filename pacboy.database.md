

<details>

<summary> BGM </summary>

```java
package pacboy.database;

import javax.sound.sampled.*;
import java.io.BufferedInputStream;
import java.io.File;
import java.io.FileInputStream;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.io.IOException;

public class BGM {
	private static final Path AUDIO_PATH = Paths.get(File.separator + "pacco", "resource", "audio");
	private String fileName;
	private boolean isLoop;
	private Clip clip = null;
	private FloatControl gainControl;

	public BGM(String fileName, boolean isLoop, float volume) {
		File audioFilePath = new File(AUDIO_PATH.toString(), fileName);
		try (AudioInputStream ais = AudioSystem
				.getAudioInputStream(new BufferedInputStream(new FileInputStream(audioFilePath)));) {
			this.fileName = fileName;
			this.isLoop = isLoop;
			clip = AudioSystem.getClip();
			clip.open(ais);
			gainControl = (FloatControl) clip.getControl(FloatControl.Type.MASTER_GAIN);
			gainControl.setValue(volume); // 사운드 크기
		} catch (UnsupportedAudioFileException e) {
			e.printStackTrace();
		} catch (LineUnavailableException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	public void start() {
		clip.setFramePosition(0);
		clip.start();
		if (isLoop == true)
			clip.loop(Clip.LOOP_CONTINUOUSLY);
	}

	public void stop() {
		clip.stop();
	}
}
```

</details>

<details>

<summary> Maze </summary>

```java
package pacboy.database;

import java.io.BufferedReader;
import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;
import java.util.Properties;

public class Maze {

	/* 미로 파일 경로 */
	static final String DATABASE_PATH = Paths.get(File.separator + "pacco", "resource", "database").toString();
	private static final String INDEX_FORMAT = "Index%d";

	/* 2차원 동적배열 미로 */
	private List<Integer[]> maze = new ArrayList<>();

	/* 미로 레벨 */
	private String level;
	private int value;
	/* 미로 가로 사이즈 */
	private int sizeOfMaze;
	/* 유령 초기 위치 */
	private int[] ghostInitLocation = new int[2];
	/* 팩보이 초기 위치 */
	private int[] pacboyInitLocation = new int[2];
	/* 벽 갯수 */
	private int numOfBricks = 0;
	/* 코인 갯수 */
	private int numOfCoins = 0;
	/* 팩보이 갯수 : 이후에 2P 모두가 만들어 진다면 (심화) */
	private int numOfPacBoy = 1;
	/* 유령 갯수 : 미로에서 0의 갯수중 유저의 갯수를 1개 빼야됨. */
	private int numOfGhosts = -1;

	/* 벽 위치 좌표 */
	private static ArrayList<int[]> wallMap = new ArrayList<int[]>();

	/* 코인 위치 좌표 */
	public static ArrayList<int[]> coinMap = new ArrayList<int[]>();

	/* 미로 가져오기 */
	public List<Integer[]> getMaze() {
		int random = (int) (Math.random() * 3);
		String randomLevel = Integer.toString(random);

//		System.out.println("미로 DB 경로 확인 : " + DATABASE_PATH);
		try (BufferedReader br = new BufferedReader(
				new FileReader(DATABASE_PATH + File.separator + "MazeLevel" + randomLevel + ".ini"));) { // 미로랜덤

			Properties mazeProperties = new Properties();
			mazeProperties.load(br);
			// System.out.println("database 읽는중 ...");
			String getMazeSize = mazeProperties.getProperty("MazeSize");
			level = mazeProperties.getProperty("Level");
			sizeOfMaze = getMazeSize != null ? Integer.parseInt(getMazeSize) : 0;
			setSizeOfMaze(sizeOfMaze);
			// System.out.println("미로 사이즈 : " + sizeOfMaze);

			/* 유령,팩보이 초기위치 */
			String[] ghostInitLocationToString = mazeProperties.getProperty("Ghost").split(" ");
			String[] pacboyInitLocationToString = mazeProperties.getProperty("Pacboy").split(" ");
			ghostInitLocation[0] = Integer.parseInt(ghostInitLocationToString[0]);
			ghostInitLocation[1] = Integer.parseInt(ghostInitLocationToString[1]);
			pacboyInitLocation[0] = Integer.parseInt(pacboyInitLocationToString[0]);
			pacboyInitLocation[1] = Integer.parseInt(pacboyInitLocationToString[1]);

			/* DB에서 한줄씩 가져오기 */
			// System.out.println("===============================");
			for (int row = 0; row < sizeOfMaze; row++) {
				String rowDataOfMaze = mazeProperties.getProperty(String.format(INDEX_FORMAT, row));

				/* 미로 문자열->정수 변환 후 저장 */
				// System.out.println(rowDataOfMaze);
				String[] rowArrayOfMaze = rowDataOfMaze.split("\t");
				Integer[] rowArrayOfMazeToInt = new Integer[sizeOfMaze];
				for (int column = 0; column < sizeOfMaze; column++) {
					rowArrayOfMazeToInt[column] = Integer.parseInt(rowArrayOfMaze[column]);
					numOfBricks += (rowArrayOfMazeToInt[column] == -1) ? 1 : 0;
					numOfCoins += (rowArrayOfMazeToInt[column] == 1) ? 1 : 0;
					numOfGhosts += (rowArrayOfMazeToInt[column] == 0) ? 1 : 0;
					if (rowArrayOfMazeToInt[column] == 1) {
						int[] coinXY = new int[2];
						coinXY[0] = column;
						coinXY[1] = row;
						coinMap.add(coinXY);
					}
					if (rowArrayOfMazeToInt[column] == -1) {
						int[] wallXY = new int[2];
						wallXY[0] = column;
						wallXY[1] = row;
						wallMap.add(wallXY);
					}
					// System.out.println(numOfBricks + numOfCoins + numOfGhosts);
				}
				// System.out.print(rowArrayOfMazeToInt[i]);

				maze.add(rowArrayOfMazeToInt);
			}
			// System.out.println("===============================");

		} catch (

		FileNotFoundException fnfe) {
			fnfe.printStackTrace();
		} catch (Exception e) {
			e.printStackTrace();
		}
		return maze;
	}
	public int getMazeValue(int row, int column) {
		Integer[] rowArrayOfMaze = maze.get(row);
		value = rowArrayOfMaze[column];
		return value;
	}

	public static ArrayList<int[]> getWallMap() {
		return wallMap;
	}

	public static void setWallMap(ArrayList<int[]> wallMap) {
		Maze.wallMap = wallMap;
	}

	public static ArrayList<int[]> getCoinMap() {
		System.out.println("coinMap size : " + coinMap.size());
		return coinMap;
	}

	public static void setCoinMap(ArrayList<int[]> coinMap) {
		Maze.coinMap = coinMap;
	}

	public static String getIndexFormat() {
		return INDEX_FORMAT;
	}

	public String getLevel() {
		return level;
	}

	public void setLevel(String level) {
		this.level = level;
	}

	public int getSizeOfMaze() {

		return sizeOfMaze;
	}

	public int getNumOfBricks() {
		return numOfBricks;
	}

	public int getNumOfCoins() {
		return numOfCoins;
	}

	public int getNumOfGhosts() {
		return numOfGhosts;
	}

	public int getNumOfPacBoy() {
		return numOfPacBoy;
	}

	public void setSizeOfMaze(int sizeOfMaze) {
		this.sizeOfMaze = sizeOfMaze;
	}
	
	public int[] getGhostInitLocation() {
		System.out.printf("ghost 미로 인덱스[x][y] : [%d][%d]\n", ghostInitLocation[0], ghostInitLocation[1]);
		return ghostInitLocation;
	}

	public int[] getPacboyInitLocation() {
		System.out.printf("pacboy 미로 인덱스[x][y] : [%d][%d]\n", pacboyInitLocation[0], pacboyInitLocation[1]);
		return pacboyInitLocation;
	}

	public static void main(String[] args) {
		Maze mazeLv0 = new Maze();
		mazeLv0.getMaze();

		System.out.println("미로레벨 : " + mazeLv0.getLevel());
		System.out.println("미로사이즈 : " + mazeLv0.getSizeOfMaze());
		System.out.println("벽돌갯수 : " + mazeLv0.getNumOfBricks());
		System.out.println("코인갯수 : " + mazeLv0.getNumOfCoins());
		System.out.println("유령갯수 : " + mazeLv0.getNumOfGhosts());
		System.out.println("미로[8][8]인덱스값 : " + mazeLv0.getMazeValue(8, 8));
		mazeLv0.getGhostInitLocation();
		mazeLv0.getPacboyInitLocation();
		System.out.println("coinMap 사이즈 : " + coinMap.size());
		for (int[] xy : coinMap) {
			System.out.println("x,y : " + xy[0] + ", " + xy[1]);
		}
	}

}

```

</details>

<details>

<summary> Ranking </summary>

```java
package pacboy.database;

import java.io.*;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Collections; //정렬 기능이 있는 유틸
import java.util.Comparator;
import java.util.List;

public class Ranking {

	// 랭킹 데이터 파일 경로
	private static final String DATABASE_PATH = Paths.get(File.separator + "pacco", "resource", "database").toString();

	// 파일에서 랭킹 정보를 읽어오는 메서드
	public static List<User> readRanking() {
		List<User> ranking = new ArrayList<>();

		try (BufferedReader reader = new BufferedReader(
				new FileReader(DATABASE_PATH + File.separator + "RankRecord.ini"))) {
			String line;
			while ((line = reader.readLine()) != null) {
				String[] parts = line.split(",");
				if (parts.length == 2) {
					String name = parts[0];
					int score = Integer.parseInt(parts[1]);
					ranking.add(new User(name, score));
				}
			}
		} catch (IOException e) {
			e.printStackTrace();
		}

		return ranking;
	}

	// 사용자 정보를 삽입하는 메서드
	public static void addUserAndUpdateList(String name, int score) {

		List<User> ranking = readRanking();
		User myuser = new User(name, score);
		ranking.add(myuser);
		Collections.sort(ranking, new Descending());
		updateRanking(ranking);
	}

	// 랭킹을 읽어와서 콘솔창에 출력하는 메서드
	private static void printRanking() {
		List<User> ranking = readRanking();
		System.out.println("----- 랭킹 -----");
		for (int i = 0; i < ranking.size(); i++) {
			User user = ranking.get(i);
			System.out.println("Rank " + (i + 1) + ": " + user.name + " - " + user.score); // 랭크 1부터 나타내야 하므로 i+1,
		}
	}

	// 랭킹 업데이트 메서드
	private static void updateRanking(List<User> userList) {
		try (BufferedWriter writer = new BufferedWriter(
				new FileWriter(DATABASE_PATH + File.separator + "RankRecord.ini"))) {
			// 최대 5명의 랭킹만 파일에 저장
			for (int i = 0; i < Math.min(userList.size(), 5); i++) {
				User user = userList.get(i);
				// 사용자 이름과 점수를 파일에 쓰기
				writer.write(user.name + "," + user.score);
				writer.newLine();
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	// 내림차순 비교를 위한 Comparator 클래스
	static class Descending implements Comparator<User> {
		@Override
		public int compare(User o1, User o2) {
			// 점수를 내림차순으로 비교
			return Integer.compare(o2.score, o1.score);
		}
	}

	// 사용자 정보를 나타내는 클래스
	public static class User implements Comparable<User> {
		public String name; // 사용자 이름
		public int score; // 사용자 점수

		public User(String _name, int _score) {
			name = _name;
			score = _score;
		}

		@Override
		public String toString() {
			// 사용자 정보를 문자열로 반환
			return "[" + name + "," + score + "]";
		}

		@Override
		public int compareTo(User o) {
			// 점수를 기준으로 사용자를 비교
			return Integer.compare(this.score, o.score);
		}
	}

	public static void main(String[] args) {
		// 테스트용 사용자 데이터 생성
		User user1 = new User("user1", 5); // 사용자1 생성
		User user2 = new User("user2", 8); // 사용자2 생성
		User user3 = new User("user3", 1); // 사용자3 생성

		// 사용자 데이터를 리스트에 추가
		List<User> userList = new ArrayList<>(); // ArrayList 사용
		userList.add(user1);
		userList.add(user2);
		userList.add(user3);

		// 사용자 리스트를 점수를 기준으로 내림차순 정렬
		Collections.sort(userList, new Descending()); // sort 정렬, Descending은 내림차순

		// 정렬된 사용자 리스트 출력
		for (User user : userList) { // 배열을 반복할때 사용
			System.out.println(user.toString()); // 위에 있는 userList 5번까지 전부 훑고 출력
		}

		// 랭킹 업데이트 메서드 호출
		updateRanking(userList); // 밑에 updataRanking 호출

		// 게임 종료 후 랭킹 표시 메서드 호출
		printRanking();
	}
}
```

</details>