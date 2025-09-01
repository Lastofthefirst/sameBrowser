# Same Mouth - Cooperative Farming Game (Browser-Based, Client-Side Only)


## Game Overview

*   Cooperative farming game for 2-8 players on the same device
*   Objective: Grow and harvest as many crops as possible before being overwhelmed by squirrels, rabbits, and weeds
*   Players must work together—benefits are shared
*   Game ends when players collectively decide to take the wagon away

## Technical Implementation

*   **Framework**: SolidJS with Vite for development
*   **Rendering**: phaserjs
*   **Multiplayer**: Local only - multiple players on same device with configurable controls
*   **Input**: Support for multiple keyboards, gamepads, and touch controls

## Approach

*   Focus on input handling for multiple players first
*   Create a small lobby for character selection and control configuration
*   Implement core farming mechanics after multiplayer input is working
*   Use emojis as placeholders for assets initially

## Game Mechanics

### Core Systems

*   **Tile Map**:
    *   Size varies based on number of players
    *   Scaling formula: Map dimensions = base_size + (players × increment)
    *   Tile distribution ratios (e.g., 60% farmable, 10% obstacles, 5% role stations)
    *   Path validation: Guaranteed routes between critical stations

*   **Tile Types**:
    *   Farmable land
    *   Role-switching tiles (one per role)
    *   Wagon tiles (asset on tile, only one wagon)
    *   Impassable tiles (rocks, trees, water)
    *   Exit tiles (where wagon is pulled off)
    *   Pest drop-off tiles
    *   Wagon path tiles

## Input System Design

*   **Control Configuration**:
    *   Settings screen to map controls for each player
    *   Support for multiple keyboards (using key codes)
    *   Support for gamepads (up to 8 controllers)
    *   Support for touch controls (on-screen buttons)

*   **Default Controls**:
    *   Player 1: Arrow keys + Spacebar
    *   Player 2: WASD + F
    *   Player 3: IJKL + H
    *   Player 4: TFGH + R
    *   Gamepads: Left stick + A button
    *   Mouse: hold rightclick and move mouse to point direction, right click to action.

## Roles & Actions

*   Players can swap roles by moving to dedicated spots and pressing action button
*   Roles include: Tiller, Planter, Waterer, Weeder, Pest Catcher, Harvester
*   No cooldown or limitations on role switching
*   Any number of players can be in the same role
*   Change happens instantly with visual feedback

## Implementation Plan

1.  **Setup SolidJS/Vite project** with game canvas component
2.  **Create input system** that handles multiple keyboards and gamepads
3.  **Implement control configuration screen** to map controls per player
4.  **Create basic player movement** with directional indicators
5.  **Build tile map system** with different tile types
6.  **Implement role switching mechanics**
7.  **Add crop lifecycle system**
8.  **Implement pests and weeds**
9.  **Add wagon mechanics**
10. **Create UI for scores and game status**

## Code Structure Outline

```jsx
// Main game component
function Game() {
  const [players, setPlayers] = createSignal([]);
  const [gameState, setGameState] = createSignal('LOBBY'); // LOBBY, PLAYING, GAME_OVER
  
  // Input handling
  const { inputs } = useMultiInput(players().length);
  
  // Game loop
  createGameLoop(() => {
    if (gameState() === 'PLAYING') {
      updatePlayers(inputs());
      updateCrops();
      updatePests();
      // ... other game updates
    }
  });
  
  return (
    <div>
      {gameState() === 'LOBBY' && (
        <LobbyScreen onStartGame={setupGame} />
      )}
      {gameState() === 'PLAYING' && (
        <GameCanvas players={players()} />
      )}
      {gameState() === 'GAME_OVER' && (
        <GameOverScreen score={score()} />
      )}
    </div>
  );
}

// Input hook for multiple devices
function useMultiInput(playerCount) {
  const [inputs, setInputs] = createSignal(Array(playerCount).fill({ 
    x: 0, y: 0, action: false 
  }));
  
  // Keyboard input handling
  const handleKeyEvent = (event, playerIndex, keyMap) => {
    // Map keys to player inputs
  };
  
  // Gamepad input handling
  const updateGamepads = () => {
    // Check connected gamepads and map to players
  };
  
  onMount(() => {
    // Set up event listeners
  });
  
  onCleanup(() => {
    // Clean up event listeners
  });
  
  return { inputs };
}
```

## Player Setup Process

1.  **Lobby Screen**: Players join by pressing any button on their input device
2.  **Control Assignment**: System detects input device and assigns to next available player
3.  **Character Selection**: Each player selects a character/color
4.  **Game Start**: Once all players are ready, game begins

## Difficulty Scaling

*   Adjustable difficulty levels that affect:
    *   Weed and pest spawn rates
    *   Crop growth requirements
    *   Pest aggression
*   Scaling based on number of players

## Browser Considerations

*   **Storage**: Use localStorage for saving highscores and control preferences
*   **Performance**: Optimize for 60fps with multiple players and game entities
*   **Mobile**: Responsive design with touch controls for mobile devices
*   **Gamepad API**: Use standard Gamepad API for controller support

This approach maintains all the original game mechanics while adapting it for a client-side browser experience with local multiplayer support. The focus shifts from network synchronization to handling multiple input devices on a single machine.
