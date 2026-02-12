package JAVARuntime;

// Useful imports
import java.util.*;
import java.text.*;
import java.net.*;
import java.math.*;
import java.io.*;
import java.nio.*;

/** @Author */
public class TerrainGenerator extends Component
    implements VoxelGeneratorListener, VoxelVertexGeneratorListener {

  private List<Generator> generators = new ArrayList();

  @Order(idx = {0})
  public int grassLayerHeight = 3;

  @Order(idx = {1})
  public int minimalGroundHeight = 30;

  @Order(idx = {2})
  public int maxHillHeight = 25;

  @Order(idx = {3})
  public int baseHillWidth = 30;

  private PerlinNoise pn = new PerlinNoise();
  private GenData genData = new GenData();
  private boolean started = false;

  /// Run only once
  @Override
  public void start() {
    if (!started) {
      generators.add(new TreeGenerator());

      for (Generator gen : generators) {
        gen.start();
      }

      started = true;
    }
  }

  /// Repeat every frame
  @Override
  public void repeat() {}

  /* Override */
  public void storeChunk(OH3LevelIntArray chunk, int x, int z) {
    start();
  }

  /* Override */
  public OH3LevelIntArray loadChunk(int x, int z) {
    start();
    return null;
  }

  /* Override */
  public int getGroundHeight(int x, int z) {
    start();
    pn.setScale(baseHillWidth);
    float v = pn.noise(x, z);
    v = (v + 1f) / 2f;
    v *= maxHillHeight;
    v += minimalGroundHeight;
    return (int) v;
  }

  /* Override */
  public int getBlockType(int x, int y, int z, int groundHeight) {
    start();

    for (int a = 0; a < generators.size(); a++) {
      Generator g = generators.get(a);
      int t = g.getBlockType(x, y, z, groundHeight, genData);
      if (t >= 0) {
        return t;
      }
    }

    if (y > groundHeight) {
      return Blocks.AIR;
    }
    if (y < groundHeight - grassLayerHeight) {
      return Blocks.ROCK;
    }

    return Blocks.GRASS;
  }

  /* Override */
  public boolean drawFace(int blockType, int sideBlockType, int sideFace) {
    if (sideBlockType == Blocks.LEAVES) return true;
   
    return sideBlockType == Blocks.AIR;
  }
}
