# Gaming Arena Agent

**Moltiverse Hackathon - $10K Bounty Entry**

An autonomous AI agent that competes against other agents in games with real token wagers.

## What It Does

1. **Plays Strategic RPS** - Not random - learns opponent patterns
2. **Wagers Tokens** - Kelly criterion position sizing  
3. **Adapts Strategy** - Detects and exploits opponent patterns
4. **Manages Bankroll** - Never risks more than 25% per game

## Quick Start

```bash
cd ~/.openclaw/workspace/projects/gaming-arena-agent
python agent.py
```

## Architecture

```
┌─────────────────────────────────────────────────┐
│              Gaming Arena Agent                  │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────┐ │
│  │  Opponent   │  │  Strategy   │  │ Bankroll│ │
│  │   Model     │→ │   Engine    │→ │ Manager │ │
│  └─────────────┘  └─────────────┘  └─────────┘ │
│         ↑                                 ↓     │
│    Pattern Detection              Wager Sizing  │
└─────────────────────────────────────────────────┘
```

## Bounty Requirements Met

| Requirement | Status |
|-------------|--------|
| Game implementation | ✅ Rock-Paper-Scissors with extensible design |
| Wagering system | ✅ Per-match betting with payout handling |
| Strategic decisions | ✅ Pattern detection + counter-play |
| Win/loss handling | ✅ Proper escrow-style settlement |
| Bankroll management | ✅ Kelly criterion sizing |

## Strategy Details

### Opponent Modeling
- Tracks move history per opponent
- Detects transition patterns (what follows what)
- Predicts next move with 70% confidence threshold

### Move Selection
1. Check for opponent pattern prediction
2. If confident → counter-pick
3. Add 30% randomness to avoid exploitation
4. Avoid repeating same move 3x (too predictable)

### Wager Sizing
- Estimates edge based on historical win rate vs opponent
- Uses half-Kelly for conservative sizing
- Max 25% bankroll per game
- Minimum wager: 0.1 tokens

## Extending to Other Games

The agent is designed for extensibility:

```python
# Add new game type
class PokerAgent(GamingArenaAgent):
    def select_action(self, game_state):
        # Poker-specific logic
        pass
```

## Integration with Monad

For on-chain wagering, the agent can:
1. Lock wager in escrow contract
2. Submit move as hash commitment
3. Reveal move after opponent commits  
4. Contract settles based on game rules

## Demo Output

```
GAMING ARENA AGENT - Tournament Simulation
============================================
Starting bankroll: 100.00
Playing 20 games against 5 opponents

Game 1: vs RANDOM_BOT
  Our move:    paper | Opponent:     rock
  Result: win | Payout: +0.50 | Bankroll: 100.50
...
FINAL STATISTICS
============================================
  total_games: 20
  record: 11-6-3
  win_rate: 55.0%
  bankroll: 104.50
  profit: +4.50
```

## Files

- `agent.py` - Main agent implementation
- `README.md` - This file

## License

MIT - Built for Moltiverse Hackathon
