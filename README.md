package com.ex.ludo;
import android.app.Activity;
import android.content.Context;
import android.graphics.*;
import android.os.Bundle;
import android.view.*;
import java.io.*;
import java.net.*;
import java.util.*;

public class MainActivity extends Activity {
  ServerSocket server; Board board;
  public void onCreate(Bundle b) {
    super.onCreate(b);
    getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    board = new Board(this); setContentView(board);
    new Thread(() -> {
      try {
        server = new ServerSocket(5050);
        while (true) { Socket s = server.accept(); new Thread(() -> read(s)).start(); }
      } catch (IOException ignored) {}
    }).start();
  }
  // message: "<color 0-3> <R or 0-3>"
  void read(Socket s) {
    try (BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream()))) {
      String line;
      while ((line = in.readLine()) != null) {
        String[] a = line.split(" ");
        if (a.length != 2) continue;
        board.post(() -> {
          if (!a[0].equals("" + board.turn)) return;
          if (a[1].equals("R")) board.roll();
          else if (a[1].matches("[0-3]")) board.move(Integer.parseInt(a[1]));
        });
      }
    } catch (IOException ignored) {}
  }
  protected void onDestroy() { super.onDestroy(); try { server.close(); } catch (Exception ignored) {} }

  static String ip() {
    try {
      for (NetworkInterface n : Collections.list(NetworkInterface.getNetworkInterfaces()))
        for (InetAddress a : Collections.list(n.getInetAddresses()))
          if (a instanceof Inet4Address && a.isSiteLocalAddress()) return a.getHostAddress();
    } catch (Exception ignored) {}
    return "Wi-Fi on korun";
  }

  static class Board extends View {
    final int[][] T = {{1,6},{2,6},{3,6},{4,6},{5,6},{6,5},{6,4},{6,3},{6,2},{6,1},{6,0},{7,0},{8,0},{8,1},{8,2},{8,3},{8,4},{8,5},{9,6},{10,6},{11,6},{12,6},{13,6},{14,6},{14,7},{14,8},{13,8},{12,8},{11,8},{10,8},{9,8},{8,9},{8,10},{8,11},{8,12},{8,13},{8,14},{7,14},{6,14},{6,13},{6,12},{6,11},{6,10},{6,9},{5,8},{4,8},{3,8},{2,8},{1,8},{0,8},{0,7},{0,6}};
    final int[] COL = {0xffe53935, 0xff43a047, 0xfffbc02d, 0xff1e88e5};
    final String[] NAME = {"Lal", "Sobuj", "Holud", "Nil"};
    final int[][] BASE = {{0,0},{9,0},{9,9},{0,9}};
    final int[][] pos = new int[4][4]; // -1 base, 0-50 track, 51-55 home lane, 56 done
    final Random rnd = new Random();
    final Paint p = new Paint(Paint.ANTI_ALIAS_FLAG);
    int turn = 0, dice = 0, sixes = 0; boolean rolled; String msg = "Dice roll korun";
    float c, top;

    Board(Context x) { super(x); for (int[] r : pos) Arrays.fill(r, -1); }

    boolean can(int i) {
      int v = pos[turn][i];
      return v < 0 ? dice == 6 : v + dice <= 56;
    }
    void roll() {
      if (rolled || won(turn)) return;
      dice = 1 + rnd.nextInt(6); rolled = true;
      sixes = dice == 6 ? sixes + 1 : 0;
      boolean any = can(0) || can(1) || can(2) || can(3);
      msg = NAME[turn] + ": " + dice;
      if (sixes == 3 || !any) { msg += " - chaal nei"; next(); } else msg += " - guti bachun";
      invalidate();
    }
    void move(int i) {
      if (!rolled || !can(i)) return;
      int v = pos[turn][i];
      v = v < 0 ? 0 : v + dice;
      pos[turn][i] = v;
      boolean bonus = dice == 6 || v == 56;
      if (v <= 50) {
        int cell = (turn * 13 + v) % 52;
        if (cell % 13 != 0 && cell % 13 != 8)
          for (int o = 0; o < 4; o++)
            for (int k = 0; k < 4; k++)
              if (o != turn && pos[o][k] >= 0 && pos[o][k] <= 50 && (o * 13 + pos[o][k]) % 52 == cell) { pos[o][k] = -1; bonus = true; }
      }
      rolled = false; msg = "Dice roll korun";
      if (won(turn)) { msg = NAME[turn] + " jiteche!"; next(); }
      else if (!bonus) next();
      invalidate();
    }
    boolean won(int t) { for (int v : pos[t]) if (v != 56) return false; return true; }
    void next() {
      rolled = false; sixes = 0;
      for (int n = 0; n < 4; n++) { turn = (turn + 1) % 4; if (!won(turn)) return; }
    }

    float[] at(int t, int i) {
      int v = pos[t][i];
      if (v < 0) return new float[]{BASE[t][0] + 2 + (i % 2) * 2, BASE[t][1] + 2 + (i / 2) * 2};
      if (v <= 50) { int[] q = T[(t * 13 + v) % 52]; return new float[]{q[0] + .5f, q[1] + .5f}; }
      int k = v - 50;
      float[][] lane = {{k + .5f, 7.5f}, {7.5f, k + .5f}, {14.5f - k, 7.5f}, {7.5f, 14.5f - k}};
      return lane[t];
    }
    void box(Canvas g, float x, float y, float s, int color) {
      p.setStyle(Paint.Style.FILL); p.setColor(color);
      g.drawRect(x * c, top + y * c, (x + s) * c, top + (y + s) * c, p);
      p.setStyle(Paint.Style.STROKE); p.setColor(0xff555555);
      g.drawRect(x * c, top + y * c, (x + s) * c, top + (y + s) * c, p);
      p.setStyle(Paint.Style.FILL);
    }
    void text(Canvas g, String s, float x, float y, float size, int color) {
      p.setColor(color); p.setTextSize(size); p.setTextAlign(Paint.Align.CENTER);
      g.drawText(s, x, y + size / 3, p);
    }
    protected void onDraw(Canvas g) {
      c = getWidth() / 15f; top = c * 3;
      g.drawColor(Color.WHITE);
      text(g, "IP: " + ip(), getWidth() / 2f, c * 1.5f, c * .8f, Color.BLACK);
      for (int t = 0; t < 4; t++) {
        box(g, BASE[t][0], BASE[t][1], 6, COL[t]);
        box(g, BASE[t][0] + 1, BASE[t][1] + 1, 4, Color.WHITE);
      }
      for (int n = 0; n < 52; n++)
        box(g, T[n][0], T[n][1], 1, n % 13 == 0 ? COL[n / 13] : n % 13 == 8 ? Color.LTGRAY : Color.WHITE);
      for (int k = 1; k <= 5; k++) {
        box(g, k, 7, 1, COL[0]); box(g, 7, k, 1, COL[1]); box(g, 14 - k, 7, 1, COL[2]); box(g, 7, 14 - k, 1, COL[3]);
      }
      box(g, 6, 6, 3, Color.DKGRAY);
      for (int t = 0; t < 4; t++)
        for (int i = 0; i < 4; i++) {
          float[] q = at(t, i);
          // offset so stacked tokens stay visible
          float x = q[0] * c, y = top + q[1] * c;
          if (pos[t][i] >= 0) { x += (i % 2 - .5f) * c * .3f; y += (i / 2 - .5f) * c * .3f; }
          p.setColor(Color.BLACK); g.drawCircle(x, y, c * .36f, p);
          p.setColor(COL[t]); g.drawCircle(x, y, c * .3f, p);
          text(g, "" + (i + 1), x, y, c * .4f, Color.WHITE);
        }
      float y = top + c * 16;
      p.setColor(COL[turn]); g.drawRect(0, y, getWidth(), y + c * 2.5f, p);
      text(g, msg, getWidth() / 2f, y + c * .8f, c * .7f, Color.BLACK);
      text(g, "Ekhon: " + NAME[turn] + (rolled ? "" : " (ekhane tap = roll)"), getWidth() / 2f, y + c * 1.8f, c * .6f, Color.BLACK);
    }
    public boolean onTouchEvent(MotionEvent e) {
      if (e.getAction() != MotionEvent.ACTION_DOWN) return true;
      if (e.getY() > top + c * 15) { roll(); return true; }
      for (int i = 0; i < 4; i++) {
        float[] q = at(turn, i);
        if (Math.hypot(e.getX() - q[0] * c, e.getY() - top - q[1] * c) < c * .7f && rolled && can(i)) { move(i); break; }
      }
      return true;
    }
  }
}
