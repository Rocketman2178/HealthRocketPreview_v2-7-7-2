# Health Rocket Database Schema Summary
*Essential schema information for AI development assistance*
*Version: 2.7.7 | Updated: January 2025*

## 🎯 **QUICK REFERENCE**

**Database**: PostgreSQL via Supabase  
**Project ID**: HealthRocketBeta_v1-4  
**Total Tables**: 45+ core tables  
**Primary Purpose**: Health optimization game with social features

## 🏗️ **CORE TABLE ARCHITECTURE**

### **👤 Users & Authentication**
```sql
-- Primary user table with game statistics
users (
  id UUID PRIMARY KEY,           -- References auth.users(id)
  email TEXT NOT NULL,
  name TEXT,
  fuel_points INTEGER DEFAULT 0, -- Current total FP
  burn_streak INTEGER DEFAULT 0, -- Consecutive days active
  level INTEGER DEFAULT 1,       -- Player level (1-100)
  health_score NUMERIC(4,2) DEFAULT 7.8, -- Health assessment score
  healthspan_years NUMERIC(5,2), -- Calculated healthspan extension
  lifespan INTEGER DEFAULT 85,   -- Expected lifespan
  onboarding_completed BOOLEAN DEFAULT false,
  contest_credits INTEGER DEFAULT 2, -- Monthly contest entries
  lifetime_fp INTEGER DEFAULT 0, -- Total FP ever earned
  notification_preferences JSONB -- SMS/email/push settings
)
```

### **🎮 Game Mechanics**
```sql
-- User's active challenges (21-day health challenges)
challenges (
  user_id UUID REFERENCES users(id),
  challenge_id TEXT REFERENCES challenge_library(id),
  status TEXT, -- 'active', 'completed', 'failed'
  verification_count INTEGER DEFAULT 0, -- Posts submitted
  daily_actions_completed INTEGER DEFAULT 0,
  UNIQUE(user_id, challenge_id) -- One challenge per user at a time
)

-- Long-term quest progress (90-day quests)  
quests (
  user_id UUID REFERENCES users(id),
  quest_id TEXT REFERENCES quest_library(id),
  status TEXT, -- 'active', 'completed'
  progress NUMERIC(5,2) DEFAULT 0, -- 0-100%
  daily_boosts_completed INTEGER DEFAULT 0,
  UNIQUE(user_id, quest_id)
)

-- Contest participation tracking
contests (
  user_id UUID REFERENCES users(id),
  contest_id TEXT,
  verification_count INTEGER DEFAULT 0, -- Verified posts
  verifications_required INTEGER DEFAULT 3, -- Posts needed to win
  user_name TEXT, -- Cached for leaderboards
  UNIQUE(user_id, contest_id)
)
```

### **💰 Fuel Points System (UNIFIED)**
```sql
-- PRIMARY FP tracking table (NEW SYSTEM)
fp_earnings (
  user_id UUID REFERENCES users(id),
  source TEXT NOT NULL, -- 'boost', 'challenge', 'quest', 'assessment', 'contest'
  source_id UUID,       -- ID of specific boost/challenge/etc
  fp_amount INTEGER NOT NULL, -- Amount earned
  earned_at TIMESTAMPTZ DEFAULT now(),
  date DATE DEFAULT CURRENT_DATE,
  description TEXT,     -- Human-readable description
  user_name TEXT,      -- Cached for performance
  
  UNIQUE(user_id, source, source_id, date) -- Prevents duplicate FP awards
)

-- Monthly leaderboard rankings
monthly_fp_totals (
  user_id UUID REFERENCES users(id),
  year INTEGER NOT NULL,
  month INTEGER NOT NULL,
  total_fp INTEGER DEFAULT 0, -- FP earned in that month
  rank INTEGER,               -- Leaderboard position
  user_name TEXT,            -- Cached for leaderboards
  UNIQUE(user_id, year, month)
)

-- Legacy daily summaries (BEING PHASED OUT)
daily_fp (
  user_id UUID REFERENCES users(id),
  date DATE DEFAULT CURRENT_DATE,
  fp_earned INTEGER DEFAULT 0,
  boosts_completed INTEGER DEFAULT 0,
  challenges_completed INTEGER DEFAULT 0,
  UNIQUE(user_id, date)
)
```

### **🏥 Health Tracking**
```sql
-- Monthly health assessments  
health_assessments (
  user_id UUID REFERENCES users(id),
  expected_lifespan INTEGER NOT NULL,
  expected_healthspan INTEGER NOT NULL,  
  health_score NUMERIC(4,2) NOT NULL,    -- Overall score 0-10
  healthspan_years NUMERIC(5,2) NOT NULL, -- Years extended
  mindset_score NUMERIC(4,2) NOT NULL,   -- Individual category scores
  sleep_score NUMERIC(4,2) NOT NULL,
  exercise_score NUMERIC(4,2) NOT NULL,
  nutrition_score NUMERIC(4,2) NOT NULL,
  biohacking_score NUMERIC(4,2) NOT NULL,
  health_goals TEXT,
  gender TEXT, -- 'Male', 'Female', 'Prefer Not To Say'
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Connected health devices
user_devices (
  user_id UUID REFERENCES users(id),
  provider TEXT NOT NULL, -- 'oura', 'garmin', 'fitbit', etc.
  device_id TEXT NOT NULL,
  is_connected BOOLEAN DEFAULT true,
  last_sync TIMESTAMPTZ,
  UNIQUE(user_id, provider)
)
```

### **⚡ Daily Mechanics**  
```sql
-- Daily boost completions (7-day cooldown per boost)
completed_boosts (
  user_id UUID REFERENCES users(id),
  boost_id TEXT NOT NULL, -- e.g., 'morning_sunlight', 'cold_shower'
  completed_at TIMESTAMPTZ DEFAULT now(),
  completed_date DATE DEFAULT CURRENT_DATE,
  boost_name TEXT, -- Human-readable name
  UNIQUE(user_id, boost_id, completed_date) -- Once per day per boost
)

-- Available boost codes for bonus FP
boost_codes (
  id UUID PRIMARY KEY,
  code TEXT UNIQUE NOT NULL,   -- User-entered code
  name TEXT NOT NULL,          -- Display name
  fp_value INTEGER NOT NULL,   -- FP awarded
  max_uses INTEGER,            -- Usage limit
  uses_count INTEGER DEFAULT 0,
  expires_at TIMESTAMPTZ,
  is_active BOOLEAN DEFAULT true
)
```

## 🔑 **CRITICAL BUSINESS RULES**

### **Fuel Points Awards**
```sql
-- Standard FP values
Daily Boosts: 10 FP each (7-day cooldown per boost type)
Challenge Completion: 50-200 FP (based on tier 0/1/2)  
Quest Weekly Action: 30 FP per action
Health Assessment: 100 FP (30-day cooldown)
Contest Verification: 20 FP per verified post
Boost Codes: Variable FP (admin-defined)

-- Bonus multipliers
Streak Bonus: +10 FP for consecutive days (via burn_streak)
Assessment Improvement: +50 FP for health score increases
```

### **Game Progression**
```sql
-- Level calculation: Every 500 FP = 1 level up
-- Burn streak: Consecutive days with any FP earning
-- Contest eligibility: Requires contest_credits > 0 (refreshed monthly)
-- Prize tiers: Hero (top 50%) and Legend (top 10%) based on monthly FP
```

### **Data Integrity Rules**
```sql
-- No duplicate FP awards: Enforced by unique constraints
-- One active challenge per user: UNIQUE(user_id, challenge_id)
-- Health assessment cooldown: 30 days between assessments
-- Boost cooldowns: 7 days between same boost completions
```

## 📊 **COMMON QUERY PATTERNS**

### **Dashboard Data**
```sql
-- Get user's current game status
SELECT 
  u.fuel_points, u.burn_streak, u.level, u.health_score,
  u.healthspan_years, u.contest_credits,
  COUNT(c.id) as active_challenges,
  COUNT(q.id) as active_quests
FROM users u
LEFT JOIN challenges c ON u.id = c.user_id AND c.status = 'active'  
LEFT JOIN quests q ON u.id = q.user_id AND q.status = 'active'
WHERE u.id = $1;
```

### **Today's Stats**
```sql
-- Get today's completed activities
SELECT 
  COUNT(DISTINCT cb.boost_id) as boosts_completed,
  COALESCE(SUM(fp.fp_amount), 0) as fp_earned_today
FROM users u
LEFT JOIN completed_boosts cb ON u.id = cb.user_id 
  AND cb.completed_date = CURRENT_DATE
LEFT JOIN fp_earnings fp ON u.id = fp.user_id 
  AND fp.date = CURRENT_DATE  
WHERE u.id = $1;
```

### **FP Transaction History**
```sql
-- Get user's recent FP activity
SELECT source, fp_amount, earned_at, description
FROM fp_earnings 
WHERE user_id = $1 
ORDER BY earned_at DESC 
LIMIT 20;
```

### **Leaderboards**
```sql  
-- Monthly FP leaderboard
SELECT user_name, total_fp, rank
FROM monthly_fp_totals
WHERE year = $1 AND month = $2
ORDER BY total_fp DESC
LIMIT 50;
```

## 🛠️ **KEY RPC FUNCTIONS**

### **Core Game Functions**
```sql
-- Award fuel points (used by all game mechanics)
award_fuel_points(
  p_user_id UUID,
  p_source TEXT,
  p_source_id UUID,
  p_amount INTEGER,
  p_description TEXT
) RETURNS JSONB

-- Complete daily boost
complete_boost(
  p_user_id UUID,
  p_boost_id TEXT
) RETURNS JSONB -- Returns {success: boolean, fp_earned: integer}

-- Start new challenge  
start_challenge(
  p_user_id UUID,
  p_challenge_id TEXT
) RETURNS JSONB

-- Complete quest weekly action
complete_quest_weekly_action(
  p_user_id UUID,
  p_quest_id TEXT, 
  p_week_number INTEGER,
  p_action_index INTEGER
) RETURNS JSONB

-- Update health assessment
update_health_assessment_v4(
  p_user_id UUID,
  p_health_data JSONB
) RETURNS JSONB
```

### **Stats & Dashboard Functions**
```sql
-- Get today's stats
get_today_stats(p_user_id UUID) RETURNS JSONB
-- Returns: {boosts_completed, fp_earned_today, burn_streak, etc.}

-- Get community leaderboard
get_community_leaderboard(p_limit INTEGER DEFAULT 10) RETURNS JSONB

-- Calculate next level progress
calculate_next_level_points(p_user_id UUID) RETURNS JSONB
```

## ⚡ **PERFORMANCE NOTES**

### **Optimized Indexes**
```sql
-- Critical indexes for performance
users: (id), (email), (fuel_points DESC)  
fp_earnings: (user_id, date), (user_id, source), (earned_at DESC)
challenges: (user_id, status), (user_id, challenge_id)
completed_boosts: (user_id, completed_date), (user_id, boost_id, completed_date)
monthly_fp_totals: (year DESC, month DESC), (total_fp DESC)
```

### **Row Level Security (RLS)**
```sql
-- All user data tables have RLS enabled
-- Users can only access their own data  
-- Admin functions use service role to bypass RLS
-- Public data (leaderboards, library tables) accessible to all
```

## 🔄 **DATA FLOW & TRIGGERS**

### **FP Award Flow**
```
1. User completes action (boost/challenge/etc.)
2. Frontend calls RPC function (complete_boost, etc.)
3. RPC function calls award_fuel_points()
4. INSERT into fp_earnings table
5. Triggers fire automatically:
   - Updates users.fuel_points
   - Updates users.burn_streak  
   - Updates daily_fp (legacy)
   - Updates monthly_fp_totals
6. Return success + FP earned to frontend
```

### **Key Triggers**
```sql
-- Auto-update user's total FP when fp_earnings changes
update_user_fuel_points_trigger ON fp_earnings

-- Auto-update burn streak on FP earnings
update_burn_streak_on_fp_boost ON fp_earnings  

-- Sync legacy daily_fp table
sync_daily_fp_on_fp_earnings_change ON fp_earnings

-- Update monthly totals for leaderboards  
update_monthly_fp_totals_trigger ON fp_earnings
```

## 📱 **FRONTEND INTEGRATION**

### **React Hook Patterns**
```typescript  
// Core dashboard data
const { data, loading, error } = useDashboardData(userId);

// Today's activity status  
const { boosts, canCompleteMore } = useBoostState(userId);

// Active challenges
const { challenges, startChallenge } = useChallengeManager(userId);

// Quest progression
const { quests, completeWeeklyAction } = useQuestManager(userId);
```

### **Common API Call Pattern**
```typescript
// Standard RPC call pattern used throughout app
const { data, error } = await supabase.rpc('function_name', {
  p_user_id: userId,
  p_parameter: value
});

if (error) throw error;
if (!data?.success) throw new Error(data?.error);

// Trigger dashboard refresh
window.dispatchEvent(new CustomEvent('dashboardUpdate', {
  detail: { fpEarned: data.fp_earned }
}));
```

## 🎯 **TYPE DEFINITIONS**

### **Core TypeScript Interfaces**
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  fuel_points: number;
  burn_streak: number;
  level: number;
  health_score: number;
  healthspan_years: number;
  contest_credits: number;
}

interface FPEarning {
  user_id: string;
  source: 'boost' | 'challenge' | 'quest' | 'assessment' | 'contest';
  source_id?: string;
  fp_amount: number;
  earned_at: string;
  description: string;
}

interface Challenge {
  user_id: string;
  challenge_id: string;
  status: 'active' | 'completed' | 'failed';
  verification_count: number;
  daily_actions_completed: number;
}

interface BoostCompletion {
  user_id: string;
  boost_id: string;
  completed_date: string;
  boost_name: string;
}
```

## 🚨 **MIGRATION STATUS**

### **Current System State**
- ✅ **NEW**: `fp_earnings` is the primary FP tracking system
- ⚠️ **LEGACY**: `daily_fp` still exists but being phased out
- ✅ **UNIFIED**: All new FP awards go through `fp_earnings`
- ✅ **BACKWARDS COMPATIBLE**: Old queries still work during transition

### **Database Connection**
- **Supabase Project**: HealthRocketBeta_v1-4
- **Environment**: Configure via VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
- **Local Development**: Supabase CLI with config.toml
- **Schema Management**: Use Supabase migrations, not local SQL files

---

## 📚 **FULL DOCUMENTATION ACCESS**

**For Complete Details:**
- Full schema: Available in Supabase Studio UI
- Complete documentation: `.bolt/ignore/SCHEMA_DOCUMENTATION.md` 
- Migration files: `supabase/migrations/` (when created)

**This summary provides 80% of needed context in 5% of the file size**

*Last Updated: January 2025*