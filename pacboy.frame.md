

<details>

<summary> InGameFrame  </summary>

```java
package pacboy.frame;

import java.awt.Color;
import java.awt.Dimension;
import java.awt.Font;
import java.awt.Graphics;
import java.awt.Image;
import java.awt.LayoutManager;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import java.io.File;
import java.nio.file.Paths;
import java.util.ArrayList;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingUtilities;
import javax.swing.Timer;

import pacboy.character.Coin;
import pacboy.character.Ghost;
import pacboy.character.GhostMoveManager;
import pacboy.character.Pacboy;
import pacboy.character.PacboyMoveManager;
import pacboy.database.BGM;
import pacboy.database.Maze;
import pacboy.frame.inter.UserInterface;

public class InGameFrame extends JFrame implements UserInterface, ActionListener {

	/* 파일 경로 */
	private static final String DEFAULT_PATH = Paths.get(File.separator + "pacco", "resource").toString();

	private String nickName;
	private Timer timer;
	private int time = 20; // 제한시간 20초
	private Maze maze = new Maze();
	private Ghost ghost;
	private Pacboy pacboy;
	private Coin coin;
	private static ArrayList<Coin> coinManager = new ArrayList<Coin>();
	private JLabel timerLabel;
	private JLabel scoreLabel;

	private GhostMoveManager ghostMove;
	private PacboyMoveManager pacboyMove;
	private boolean gameOver;
	private BGM bgm;

	public static ArrayList<Coin> getCoinManager() {
		return coinManager;
	}

	public void setCoinManager(ArrayList<Coin> coinManager) {
		this.coinManager = coinManager;
	}

	public JLabel getScoreLabel() {
		return scoreLabel;
	}

	public void setScoreLabel(JLabel scoreLabel) {
		this.scoreLabel = scoreLabel;
	}

	public String getNickName() {
		return nickName;
	}

	public Timer getTimer() {
		return timer;
	}

	public BGM getBgm() {
		return bgm;
	}

	// 생성자
	public InGameFrame(String nickName) {
		this.nickName = nickName;
		// 창 타이틀 및 사이즈
		setTitleAndSize();
		// 배경화면
		JPanel MazeImgPanel = new JPanel(null) {
			@Override
			protected void paintComponent(Graphics graphics) {
				super.paintComponent(graphics);
				ImageIcon imageIcon = new ImageIcon(
						Paths.get(DEFAULT_PATH + File.separator + "images", "MazeLevel" + maze.getLevel() + ".png").toString()); // 맵 랜덤
				Image image = imageIcon.getImage();
				graphics.drawImage(image, -5, +5, 400, 440, this);
			}
		};

		// 미로에 객체 추가하는 부분(유령, 팩보이, 코인, 점수, 타이머 등등)
		setComponent(MazeImgPanel);
		// 패널에 미로추가 (객체를 먼저 추가해야 미로가 안사라짐)
		add(MazeImgPanel);

		bgm = new BGM("ingame.wav", true, -30.0f);
		// 스레드 시작
		bgm.start();
		timer.start();
		new Thread(ghostMove).start();

		setWindowLocation();
		setCloseOption();
		setResizableOption(false);
		setVisibleOption(true);

	}

	@Override
	public void setTitleAndSize() {
		maze.getMaze();
		this.setTitle("Pacboy");
		this.setSize(maze.getSizeOfMaze() * 41, maze.getSizeOfMaze() * 48);
	}

	@Override
	public JPanel setPanel() {
		return new JPanel();
	}

	@Override
	public void setLayoutManager(LayoutManager layoutManager, JPanel panel) {
		panel.setLayout(layoutManager);
	}

	@Override
	public void setComponent(JPanel panel) {
		// 팩보이 및 유령 생성
		ghost = new Ghost(maze.getGhostInitLocation());
		pacboy = new Pacboy(maze.getPacboyInitLocation());
		// 백그라운드 팩보이 및 유령 생성
		pacboyMove = new PacboyMoveManager(pacboy, ghost, this);
		ghostMove = new GhostMoveManager(pacboy, ghost, this);

		// 시간 레이블
		timerLabel = new JLabel("20");
		timerLabel.setForeground(Color.WHITE);
		timerLabel.setFont(new Font("Cooper Black", Font.PLAIN, 20));
		timerLabel.setBounds(100, 5, 50, 50);

		// 점수 레이블
		scoreLabel = new JLabel(" " + pacboy.getScore());
		scoreLabel.setForeground(Color.WHITE);
		scoreLabel.setFont(new Font("Cooper Black", Font.PLAIN, 20));
		scoreLabel.setBounds(300, 5, 50, 50);

		// 20초 제한시간 생성
		timer = new Timer(1000, this);
		timer.setRepeats(true);

		panel.add(timerLabel);
		panel.add(scoreLabel);
		add(panel);
		add(pacboy);
		add(ghost);

		// 미로에 코인 생성
		for (int[] xy : maze.getCoinMap()) {
			coin = new Coin(xy[0], xy[1]);
			add(coin);
			coinManager.add(coin);
		}
	}

	@Override
	public void setWindowLocation() {
		Toolkit toolkit = Toolkit.getDefaultToolkit();
		Dimension dimension = toolkit.getScreenSize();
		setLocation(dimension.width / 2 - 250, dimension.height / 2 - 400);

	}

	@Override
	public void setCloseOption() {
		this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
	}

	@Override
	public void setResizableOption(boolean option) {
		this.setResizable(option);
	}

	@Override
	public void setVisibleOption(boolean option) {

		this.setVisible(option);
	}

	@Override
	public void dispose() {
		super.dispose();

	}

	@Override
	public void actionPerformed(ActionEvent e) {
		time--;
		this.timerLabel.setText(String.valueOf(time));
		if (time < 0) {
			gameOver = true;
			ghost.setShouldStop(true);
			remove(pacboy);
			timer.stop();
			bgm.stop();
			coinManager = new ArrayList<Coin>();
			this.dispose();
			new OutroFrame(pacboy.getScore(), gameOver, nickName);
		}
	}

	public static void main(String[] args) {
		String nickname = "paccoInGameTest"; // 게임을 시작할 때 사용할 닉네임 설정하므로 필요없음
		SwingUtilities.invokeLater(() -> new InGameFrame(nickname));
		System.out.println("절대 경로 : " + DEFAULT_PATH);
	}

}
```

</details>

<details>

<summary> IntroFrame </summary>

```java
package pacboy.frame;

import javax.swing.*;

import pacboy.database.BGM;
import pacboy.frame.inter.UserInterface;

import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.File;
import java.nio.file.Paths;

public class IntroFrame extends JFrame implements UserInterface, ActionListener {
	// 이미지 경로 설정
	private static final String IMAGE_PATH = Paths.get(File.separator + "pacco", "resource", "images").toString();

	private String nickName;
	private JTextField nicknameField;
	private JButton exitButton;
	private JButton startButton;
	private BGM bgm;

	public IntroFrame() {
		setTitleAndSize();
		// 배경 패널 생성
		JPanel backgroundPanel = new JPanel(null) {
			@Override
			protected void paintComponent(Graphics gp) {
				super.paintComponent(gp);
				// 배경 이미지 설정
				ImageIcon imageIcon = new ImageIcon(IMAGE_PATH + File.separator + "empty.png");
				Image image = imageIcon.getImage();
				gp.drawImage(image, 0, 0, 400, 600, this);
			}
		};

		setComponent(backgroundPanel);
		setWindowLocation();
		setCloseOption();
		setResizableOption(false);
		setVisibleOption(true);

		bgm = new BGM("intro.wav", true, -20.0f);
		bgm.start();

	}

	@Override
	public void setTitleAndSize() {
		// 타이틀 설정
		this.setTitle("Pacboy");
		// 화면 크기 설정
		this.setSize(400, 600);
	}

	@Override
	public JPanel setPanel() {
		return new JPanel();
	}

	@Override
	public void setLayoutManager(LayoutManager layoutManager, JPanel panel) {
		panel.setLayout(layoutManager);
	}

	@Override
	public void setComponent(JPanel panel) {
		// 타이틀 이미지 레이블
		JLabel introTitleLabel = new JLabel(new ImageIcon(IMAGE_PATH + File.separator + "title.png"));
		introTitleLabel.setBounds(50, 100, 300, 150);
		introTitleLabel.setHorizontalAlignment(JLabel.CENTER);

		// 닉네임 레이블
		JLabel nicknameLabel = new JLabel("Nickname");
		nicknameLabel.setFont(new Font("휴먼엑스포", Font.PLAIN, 15));
		nicknameLabel.setBounds(37, 395, 500, 40);
		nicknameLabel.setForeground(Color.WHITE);

		// 닉네임 입력 필드
		nicknameField = new JTextField();
		nicknameField.setFont(new Font("휴먼엑스포", Font.PLAIN, 15));
		nicknameField.setBounds(200, 400, 150, 30);

		// 시작 버튼
		startButton = new JButton("Start");
		startButton.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		startButton.setBounds(30, 450, 150, 50);

		// 종료 버튼
		exitButton = new JButton("Exit");
		exitButton.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		exitButton.setBounds(200, 450, 150, 50);

		startButton.addActionListener(this);
		exitButton.addActionListener(this);

		// 패널에 컴포넌트 추가
		panel.add(introTitleLabel);
		panel.add(nicknameLabel);
		panel.add(nicknameField);
		panel.add(startButton);
		panel.add(exitButton);

		add(panel);
	}

	// 팀 이름 우측 하단 작성
	public void paint(Graphics g) {
		super.paint(g);
		Font TeamName = new Font("Arial Narrow", Font.BOLD, 15);
		g.setFont(TeamName);
		g.setColor(Color.white);
		g.drawString("Team. PacCo", 300, 580);
	}

	@Override
	public void setWindowLocation() {
		Toolkit toolkit = Toolkit.getDefaultToolkit();
		Dimension dimension = toolkit.getScreenSize();
		setLocation(dimension.width / 2 - 250, dimension.height / 2 - 400);

	}

	// 프레임의 표시 설정
	@Override
	public void setVisibleOption(boolean option) {
		this.setVisible(option);

	}

	// 창 크기 설정
	@Override
	public void setResizableOption(boolean option) {

		this.setResizable(option);
	}

	// 프레임의 닫기 설정
	@Override
	public void setCloseOption() {
		this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

	}

	@Override
	public void dispose() {
		super.dispose();
	}

	@Override
	public void actionPerformed(ActionEvent e) {
		if (e.getActionCommand().equals("Start")) {
			nickName = nicknameField.getText();
			if (nickName.isEmpty()) {
				// 닉네임을 쓰지 않았을 때 알림 메시지 표시
				JOptionPane.showMessageDialog(null, "Please enter your nickname!", "Error",
						JOptionPane.INFORMATION_MESSAGE);
			} else if (nickName.length() > 8) {
				// 닉네임 길이가 8자를 초과하는 경우 알림 메시지 표시
				JOptionPane.showMessageDialog(null, "Nickname can be 8 characters or less!", "Error",
						JOptionPane.INFORMATION_MESSAGE);

				nicknameField.setText("");
				// 닉네임을 8자 초과로 입력 할 경우 해당 텍스트필드를 비움
			} else {
				// 닉네임을 입력한 후 인게임 화면으로 이동
				new InGameFrame(nickName);
				bgm.stop();
				this.dispose();
			}
		} else if (e.getActionCommand().equals("Exit")) {
			// "Exit" 버튼 눌렀을 때 경고 창 없이 종료
			System.exit(0);
		}
	}

	public static void main(String[] args) {
		// 스윙 애플리케이션 시작
		SwingUtilities.invokeLater(() -> new IntroFrame());

	}
}
```

</details>

<details>

<summary> OutroFrame </summary>

```java
package pacboy.frame;

import javax.swing.*;

import pacboy.database.BGM;
import pacboy.database.Maze;
import pacboy.database.Ranking;
import pacboy.frame.inter.UserInterface;

import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.File;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class OutroFrame extends JFrame implements UserInterface, ActionListener {

	private static final String IMAGE_PATH = Paths.get(File.separator + "pacco", "resource", "images").toString();

	private String nickName;
	private boolean gameOver;
	private int score;
	private JButton exitButton;
	private JButton restartButton;
	private BGM bgm;
	private Maze maze;



	// 랭킹 데이터를 저장할 HashMap
	static Map<String, Integer> rankingData = new HashMap<>();

	public OutroFrame(int score, boolean gameOver, String nickName) {
		this.score = score;
		this.gameOver = gameOver;
		this.nickName = nickName;

		setTitleAndSize();

		JPanel backgroundPanel = new JPanel(null) {
			@Override
			protected void paintComponent(Graphics gp) {
				super.paintComponent(gp);
				ImageIcon imageIcon = new ImageIcon(IMAGE_PATH + File.separator + "empty.png"); // 나중에 추가

				Image image = imageIcon.getImage();
				gp.drawImage(image, 0, 0, 400, 600, this);
			}
		};

		setComponent(backgroundPanel, score, nickName);

		setWindowLocation();

		setCloseOption();
		setResizableOption(false);
		setVisibleOption(true);

		if (gameOver) {
			bgm = new BGM("gameover.wav", true, -30.0f); // 아웃트로 노래 변경
			bgm.start();
		} else {
			bgm = new BGM("youwin.wav", true, -30.0f); // 아웃트로 노래 변경}
			bgm.start();
		}

	}

	@Override
	public void setTitleAndSize() {
		this.setTitle("Pacboy");
		this.setSize(400, 600);
	}

	@Override
	public JPanel setPanel() {
		return new JPanel();
	}

	@Override
	public void setLayoutManager(LayoutManager layoutManager, JPanel panel) {
		panel.setLayout(layoutManager);
	}

	@Override
	public void setComponent(JPanel panel) {
	}

	public void setComponent(JPanel panel, int score, String nickName) {
		// 승패에 따른 타이틀 레이블 변경
		JLabel outtroTitleLabel;
		if (gameOver) {
			outtroTitleLabel = new JLabel(new ImageIcon(IMAGE_PATH + File.separator + "gameover.png"));
		} else {
			outtroTitleLabel = new JLabel(new ImageIcon(IMAGE_PATH + File.separator + "youwin.png"));
		}
		outtroTitleLabel.setBounds(50, 100, 300, 50);
		outtroTitleLabel.setHorizontalAlignment(JLabel.CENTER);

		// 재시작 버튼
		restartButton = new JButton("Restart");
		restartButton.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		restartButton.setBounds(30, 455, 150, 50);

		// 종료 버튼
		exitButton = new JButton("Exit");
		exitButton.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		exitButton.setBounds(200, 455, 150, 50);

		restartButton.addActionListener(this);
		exitButton.addActionListener(this);

		// 랭킹 계산
		String rank = calculateRank(score);
		
		// 닉네임 라벨
		JLabel nickNameLabel = new JLabel("Player " + nickName);
		nickNameLabel.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		nickNameLabel.setHorizontalAlignment(JLabel.CENTER);
		nickNameLabel.setBounds(20, 160, 350, 40);
		nickNameLabel.setForeground(Color.WHITE);
		
		// 등급 라벨
		JLabel rankLabel = new JLabel("Rank " + rank);
		rankLabel.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		rankLabel.setHorizontalAlignment(JLabel.CENTER);
		rankLabel.setBounds(70, 190, 250, 50);
		rankLabel.setForeground(Color.WHITE);

		// 점수 라벨
		JLabel scoreLabel = new JLabel("Score " + score);
		scoreLabel.setFont(new Font("휴먼엑스포", Font.PLAIN, 20));
		scoreLabel.setBounds(70, 223, 250, 50);
		scoreLabel.setHorizontalAlignment(JLabel.CENTER);
		scoreLabel.setForeground(Color.WHITE);

		// 랭킹 표시 레이블
		JLabel ranklistLabel = new JLabel("Ranking");
		ranklistLabel.setFont(new Font("휴먼엑스포", Font.PLAIN, 30));
		ranklistLabel.setBounds(70, 270, 250, 50);
		ranklistLabel.setHorizontalAlignment(JLabel.CENTER);
		ranklistLabel.setForeground(new Color(243, 218, 49)); // 색상코드 사용

		// 랭킹 데이터를 가져와서 표시
		Ranking.addUserAndUpdateList(nickName, score);
		List<Ranking.User> ranking = Ranking.readRanking(); // ini파일을 읽어옴
		StringBuilder rankingText = new StringBuilder(); // StringBuilder 가변문자열을 처리하기 위한 클래스
		int rankNumber = 1;
		for (Ranking.User player : ranking) {
			rankingText.append(getRankString(rankNumber)).append(". ").append(player.name).append(" - ")
					.append(player.score).append("\n"); // .append 문자열끝에 문자열을 추가
			rankNumber++;
		}

		JTextArea rankTextArea = new JTextArea(rankingText.toString());
		rankTextArea.setFont(new Font("휴먼엑스포", Font.PLAIN, 18));
		rankTextArea.setBounds(93, 320, 250, 150);
		rankTextArea.setEditable(false);// 없을시 순위에 있는 리스트 수정이 가능해져버림
		rankTextArea.setOpaque(false);// 없을시 주변이 허옇게 바탕색이 생김
		rankTextArea.setForeground(Color.WHITE);

		// 패널에 컴포넌트 추가
		panel.add(nickNameLabel);
		panel.add(outtroTitleLabel);
		panel.add(rankLabel);
		panel.add(scoreLabel);
		panel.add(ranklistLabel);
		panel.add(rankTextArea); // 랭킹 표시 텍스트 영역 추가
		panel.add(restartButton);
		panel.add(exitButton);

		add(panel);
	}

	@Override
	public void dispose() {
		super.dispose();

	}

	@Override
	public void setWindowLocation() {
		Toolkit toolkit = Toolkit.getDefaultToolkit();
		Dimension dimension = toolkit.getScreenSize();
		setLocation(dimension.width / 2 - 250, dimension.height / 2 - 400);

	}

	public void paint(Graphics g) {
		super.paint(g);
		Font TeamName = new Font("Arial Narrow", Font.BOLD, 15);
		g.setFont(TeamName);
		g.setColor(Color.white);
		g.drawString("Team. PacCo", 300, 580);
	}

	@Override
	public void setVisibleOption(boolean option) {
		this.setVisible(option);

	}

	@Override
	public void setResizableOption(boolean option) {

		this.setResizable(option);
	}

	@Override
	public void setCloseOption() {
		this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

	}

	private String calculateRank(int score) {
		if (score < 20) {
			return "Bronze"; // 초보
		} else if (score >= 20 && score < 40) {
			return "Silver"; // 중수
		} else {
			return "Gold"; // 고수
		}
	}

	private String getRankString(int rank) {
		if (rank >= 11 && rank <= 13) {
			return rank + "th";
		}
		switch (rank % 10) {
		case 1:
			return rank + "st";
		case 2:
			return rank + "nd";
		case 3:
			return rank + "rd";
		default:
			return rank + "th";
		// 11과 13사이를 지정해주고 그 후 10을 나누게 하여 일의 자리를 나오게 한다.
		// 1등은 st, 2등은 nd, 3등은 rd, 나머지는 th로 표기
		}
	}

	@Override
	public void actionPerformed(ActionEvent e) {
		if (e.getActionCommand().equals("Restart")) {
			ArrayList<int[]> wallMap = new ArrayList<int[]>();
			ArrayList<int[]> coinMap = new ArrayList<int[]>();
			maze.setCoinMap(coinMap);
			maze.setWallMap(wallMap);
			bgm.stop();
			this.dispose();
			new InGameFrame(nickName);
		} else {
			System.exit(0);
		}

	}

	public static void main(String[] args) {
		SwingUtilities.invokeLater(() -> new OutroFrame(40, true, "paccoOutroTest"));

	}
}
```

</details>