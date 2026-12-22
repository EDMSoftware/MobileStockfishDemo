# MobileStockfishDemo

### An open-source chess analysis application demonstrating MobileStockfishExtension

**MobileStockfishDemo** is an open-source .NET MAUI application designed to demonstrate how iOS applications can integrate with [MobileStockfishExtension](https://github.com/official-stockfish/Stockfish) to perform powerful, entirely on-device chess analysis.

> **Note:** The link above points to the official Stockfish engine repository. A link to the MobileStockfishExtension project will be added when its repository is available.

The application provides an interactive chessboard, position setup tools, and a user-friendly interface for exploring Stockfish's analysis capabilities.

The goal is simple: **provide a complete, working example that developers can study, modify, and use as a starting point for their own chess applications.**

MobileStockfishDemo also serves as a testing and validation environment for MobileStockfishExtension.

## Project Goals

MobileStockfishDemo is designed around six principles:

1. **Demonstrate integration:** Show how a .NET MAUI application communicates with MobileStockfishExtension.
2. **Fully offline:** Perform all chess analysis locally without internet connectivity.
3. **Interactive exploration:** Allow users to set up positions and explore Stockfish's recommendations.
4. **Developer-friendly:** Provide clear, understandable examples of extension integration.
5. **Open source:** Make the complete demonstration application available for learning and reuse.
6. **Practical testing:** Exercise the engine's configuration, execution, and communication capabilities.

## Architecture

MobileStockfishDemo is a .NET MAUI application that communicates with MobileStockfishExtension through a platform-specific integration layer.

The application is responsible for the chessboard, user interface, chess rules, and presentation of analysis results.

MobileStockfishExtension is responsible for executing Stockfish and returning analytical information.

### MobileStockfishDemo

- Displays and manages the chessboard.
- Validates legal moves.
- Supports arbitrary position setup.
- Imports and exports chess positions.
- Sends analysis requests to MobileStockfishExtension.
- Displays evaluations and recommended continuations.
- Manages user interaction and analysis controls.

### MobileStockfishExtension

- Hosts the native Stockfish engine.
- Executes analysis requests.
- Manages engine configuration.
- Returns evaluations and principal variations.
- Supports cancellation and progress reporting.
- Runs independently of the demonstration application's chess logic.

### Communication

The proposed integration uses Apple's ExtensionFoundation framework and supported interprocess communication mechanisms.

MobileStockfishDemo will demonstrate how to:

1. Discover and initialize the extension.
2. Establish a communication channel.
3. Submit a chess position.
4. Configure analysis parameters.
5. Receive intermediate analysis updates.
6. Display final analysis results.
7. Cancel or restart analysis.
8. Handle extension errors and lifecycle events.

The exact implementation will be established during technical feasibility testing.

## Planned Features

### Interactive Chessboard

The application will provide a fully interactive chessboard.

Users will be able to:

- Move pieces using drag-and-drop or tap-to-move.
- View legal moves.
- Navigate forward and backward through moves.
- Reset to the starting position.
- Flip the board.
- Highlight the last move.
- Highlight Stockfish's recommended move.

The chessboard will operate independently of Stockfish.

### Position Setup

Users will be able to construct arbitrary chess positions.

Planned capabilities include:

- Add or remove pieces.
- Select piece colors and types.
- Clear the board.
- Restore the starting position.
- Select the side to move.
- Configure castling rights.
- Configure en passant availability.
- Validate the resulting position.

This allows developers to test Stockfish against specific tactical and positional situations.

### FEN Support

Support Forsyth-Edwards Notation (FEN) for importing and exporting chess positions.

Users will be able to:

- Paste a FEN string.
- Load a position from FEN.
- Copy the current position as FEN.
- Validate FEN input.
- Analyze imported positions.

FEN will also serve as the primary position format used when communicating with MobileStockfishExtension.

### PGN Support

Support Portable Game Notation (PGN) for loading and exploring completed chess games.

Planned capabilities include:

- Import PGN text.
- Load a complete game.
- Navigate through recorded moves.
- Select any position for analysis.
- Export the current game.

PGN handling will be implemented within MobileStockfishDemo rather than MobileStockfishExtension.

### Stockfish Analysis

Users will be able to request analysis of the current board position.

The application will display:

- Best move
- Position evaluation
- Search depth
- Nodes searched
- Principal variation
- Mate scores
- Win/draw/loss estimates, where supported

Analysis results will update as Stockfish searches deeper.

### Multiple Principal Variations

Support Stockfish's MultiPV functionality.

Users will be able to request multiple candidate continuations.

For example:

**Position Evaluation: +0.65**

| Rank | Move | Evaluation |
|---|---|---|
| 1 | Nf3 | +0.65 |
| 2 | Bc4 | +0.42 |
| 3 | d4 | +0.31 |

The values above are illustrative.

Users will be able to select a variation and explore the recommended sequence of moves on the chessboard.

### Variation Explorer

The variation explorer will allow users to investigate alternative continuations.

Planned capabilities include:

- Select a principal variation.
- Step forward through recommended moves.
- Step backward.
- Return to the original position.
- Compare multiple variations.
- Resume analysis from a selected position.

The application will preserve the original position while users explore alternatives.

### Analysis Controls

Users will be able to configure Stockfish's analysis behavior.

Planned controls include:

- Start analysis
- Stop analysis
- Restart analysis
- Maximum search depth
- Analysis time limit
- Number of principal variations
- CPU thread count
- Hash-table size

The interface will expose enough configuration to demonstrate the engine's capabilities without overwhelming casual users.

### Engine Status

A dedicated status area will display information about the engine.

Planned information includes:

- Engine version
- Initialization status
- Analysis status
- Current search depth
- Nodes searched
- Nodes per second
- Elapsed analysis time
- Error messages

This information will be particularly useful when testing MobileStockfishExtension.

## User Interface

The application will use a clean, mobile-friendly interface.

### Main Analysis Screen

The main screen will contain four primary areas.

**1. Chessboard**

An interactive board displaying the current position.

**2. Position Controls**

Controls for loading positions, setting up pieces, and navigating moves.

**3. Analysis Results**

Displays Stockfish's evaluation, best move, and principal variations.

**4. Engine Controls**

Allows users to configure and control analysis.

The layout should adapt to different iPhone and iPad screen sizes.

### Position Editor

A dedicated position editor will allow users to:

- Select pieces from a palette.
- Place pieces on the board.
- Remove pieces.
- Set position metadata.
- Validate the position.
- Begin analysis.

### Variation Viewer

A variation viewer will display Stockfish's recommended continuations.

Users will be able to navigate through the moves and return to the original position.

## Intended Platforms

### iOS and iPadOS

The initial implementation targets iOS and iPadOS devices supporting the ExtensionFoundation capabilities required by MobileStockfishExtension.

The precise minimum OS version will be established during development.

### .NET MAUI

The application will be developed using C# and .NET MAUI.

The goal is to demonstrate how a cross-platform .NET application can communicate with a native Apple application extension.

### Android

Android support may be added later.

The Android implementation would use a platform-appropriate Stockfish integration mechanism while preserving the application's shared MAUI interface and analysis logic.

Android support is not part of the initial implementation.

## Developer Integration Examples

One of the primary purposes of MobileStockfishDemo is to provide practical integration examples.

The repository will demonstrate:

- Creating an extension client.
- Establishing communication with MobileStockfishExtension.
- Sending FEN positions.
- Configuring Stockfish.
- Receiving analysis results.
- Processing principal variations.
- Handling asynchronous updates.
- Cancelling analysis.
- Managing extension lifecycle events.
- Handling errors and unavailable extensions.

The integration code should be clearly separated from the demonstration application's user interface.

Developers should be able to identify and reuse the relevant integration patterns without needing to adopt the entire application.

## Testing and Diagnostics

MobileStockfishDemo will serve as a test environment for MobileStockfishExtension.

Planned testing capabilities include:

### Functional Testing

- Verify engine initialization.
- Analyze known chess positions.
- Confirm best-move responses.
- Validate principal variations.
- Test MultiPV.
- Test cancellation.
- Test repeated analysis requests.
- Verify correct handling of invalid positions.

### Performance Testing

- Measure analysis startup time.
- Measure nodes per second.
- Compare search performance at different depths.
- Monitor memory consumption.
- Evaluate CPU utilization.
- Observe battery consumption.
- Test performance on different iPhone models.

### Reliability Testing

- Handle extension initialization failures.
- Recover from interrupted analysis.
- Test application backgrounding and resuming.
- Test extension termination.
- Verify resource cleanup.
- Confirm operation without network connectivity.

## Non-Goals

MobileStockfishDemo is not intended to compete with full-featured chess applications.

It will not initially provide:

- Online chess
- Multiplayer games
- User accounts
- Cloud analysis
- Chess puzzles
- Chess lessons
- Tournament management
- Player ratings
- Opening databases
- Automated move-quality annotations

Its primary purpose is to demonstrate and validate MobileStockfishExtension.

## Licensing

MobileStockfishDemo is intended to be distributed as an open-source project.

Because the demonstration application integrates with MobileStockfishExtension, which incorporates GPLv3-licensed Stockfish, the final licensing arrangement must comply with all applicable GPL requirements.

The demonstration application's final license will be selected and documented before its first public release.

### MobileStockfishExtension

MobileStockfishExtension incorporates the Stockfish chess engine.

Stockfish is distributed under the GNU General Public License version 3 (GPLv3).

The demonstration project will preserve all required license notices and source-code obligations.

### Reuse by Other Developers

Developers are encouraged to study and reuse the integration patterns demonstrated by this project.

However, the licensing implications of integrating MobileStockfishExtension into another application depend on the architecture and distribution arrangements.

Using a separate process or application extension does not automatically exempt a host application from GPL requirements.

Developers should evaluate their own licensing obligations before distributing applications that incorporate or depend upon GPL-covered components.

## Development Roadmap

### Phase 1: Basic Application

- [ ] Create the .NET MAUI application.
- [ ] Implement the chessboard.
- [ ] Support basic piece movement.
- [ ] Implement legal move validation.
- [ ] Support board orientation.
- [ ] Implement FEN import and export.

### Phase 2: Extension Integration

- [ ] Integrate MobileStockfishExtension.
- [ ] Establish extension communication.
- [ ] Initialize the Stockfish engine.
- [ ] Submit a FEN position.
- [ ] Retrieve the best move.
- [ ] Display the evaluation.
- [ ] Verify operation on a physical iPhone.

### Phase 3: Interactive Analysis

- [ ] Implement start/stop analysis.
- [ ] Display intermediate evaluations.
- [ ] Show search depth and node counts.
- [ ] Support configurable analysis limits.
- [ ] Implement MultiPV.
- [ ] Display principal variations.

### Phase 4: Position Exploration

- [ ] Implement the position editor.
- [ ] Add PGN import.
- [ ] Support game navigation.
- [ ] Implement the variation explorer.
- [ ] Allow analysis from arbitrary positions.

### Phase 5: Developer Documentation

- [ ] Document the integration architecture.
- [ ] Provide C# integration examples.
- [ ] Document extension configuration.
- [ ] Explain lifecycle management.
- [ ] Provide troubleshooting guidance.
- [ ] Document supported iOS versions.

### Phase 6: Release Readiness

- [ ] Test on multiple physical devices.
- [ ] Benchmark performance.
- [ ] Validate offline operation.
- [ ] Review licensing compliance.
- [ ] Verify App Store distribution requirements.
- [ ] Publish the first stable release.

## Contributing

Contributions are welcome.

Areas of particular interest include:

- .NET MAUI development
- Chessboard user interfaces
- Chess rules and notation
- Apple ExtensionFoundation integration
- Native interoperability
- Performance testing
- Automated testing
- Documentation

The project aims to provide a practical learning resource for developers interested in building chess applications with native engine analysis.

## Related Projects

### MobileStockfishExtension

The reusable, open-source Stockfish extension that provides native chess analysis capabilities.

MobileStockfishDemo is designed to demonstrate how applications can communicate with this extension.

### Stockfish

[Stockfish](https://github.com/official-stockfish/Stockfish) is a powerful, open-source chess engine developed and maintained by the Stockfish community.

Stockfish is distributed under GPLv3.

## Acknowledgments

MobileStockfishDemo builds upon the work of the Stockfish development community.

The project also uses Apple's ExtensionFoundation framework and Microsoft's .NET MAUI framework.

MobileStockfishDemo is an independent open-source project and is not affiliated with or endorsed by the official Stockfish development team.

---

**MobileStockfishDemo: Explore chess positions, understand engine analysis, and learn how to integrate Stockfish into your own applications.**
