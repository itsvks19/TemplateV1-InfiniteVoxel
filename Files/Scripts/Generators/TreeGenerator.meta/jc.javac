package JAVARuntime;

// Useful imports
import java.util.*;
import java.text.*;
import java.net.*;
import java.math.*;
import java.io.*;
import java.nio.*;

/** @Author */
public class TreeGenerator extends Generator {

  public int minTreeHeight = 3;
  public int maxTreeHeight = 5;
  public int treeWidth = 4;

  private PatternGenerator treePattern;

  @Override
  public void start() {
    createTreePattern();
    VUtils.debugPattern(treePattern);
  }

  /// Run only once
  @Override
  public int getBlockType(int x, int y, int z, int groundHeight, GenData data) {

    int th = minTreeHeight;
    int lh = 3;
    if (y > groundHeight) {
      Color pixel = treePattern.getInfinityPixel(x, z);
      if (y <= groundHeight + th) {
        float r = pixel.getFloatRed();
        if (r > 0) {
          return Blocks.WOOD_SIDE;
        }
      } else if (y >= groundHeight + th && y <= groundHeight + th + lh) {
        float g = pixel.getFloatGreen();
        if (g > 0) {
          return Blocks.LEAVES;
        } else {
          float r = pixel.getFloatRed();
          if (r > 0) {
            return Blocks.LEAVES;
          } 
        }
      }
    }
    return -1;
  }

  void createTreePattern() {
    int r = 128;
    treePattern = new PatternGenerator(r);
    treePattern.setScale(5f);
    treePattern.setMargin(0.2f);
    treePattern.build();
    int leavesWidth = (int) Math.ceil(treeWidth / 2f);

    for (int x = 0; x < r; x++) {
      for (int y = 0; y < r; y++) {
        Color pixel = treePattern.getDirectPixel(x, y);

        float v = pixel.getFloatRed();
        if (v <= 0) {

          squareLoop:
          {
            for (int x2 = x - leavesWidth; x2 < x + leavesWidth; x2++) {
              for (int y2 = y - leavesWidth; y2 < y + leavesWidth; y2++) {
                if (x2 > 0 && x2 < r) {
                  if (y2 > 0 && y2 < r) {
                    v = detectSideRed(treePattern, v, x2, y2);
                    if (v > 0) {
                      break squareLoop;
                    }
                  }
                }
              }
            }
          }

          if (v > 0) {
            pixel.setFloats(0, 1, 0);
            treePattern.setDirectPixel(x, y, pixel);
          }
        } else {
          pixel.setFloats(1, 0, 0);
          treePattern.setDirectPixel(x, y, pixel);
        }
      }
    }
    treePattern.getTexture().apply();
  }

  float detectSideRed(PatternGenerator p, float v, int x, int y) {
    if (v > 0) return v;
    Color c = p.getDirectPixel(x, y);
    if (c.getFloatRed() > 0f) {
      v = 1;
    }
    return v;
  }
}
