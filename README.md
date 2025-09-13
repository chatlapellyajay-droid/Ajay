
"use client"

import { useState } from "react"
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card"
import { Button } from "@/components/ui/button"
import { Badge } from "@/components/ui/badge"
import { Progress } from "@/components/ui/progress"
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs"
import {
  Brain,
  Lightbulb,
  Target,
  Clock,
  TrendingUp,
  BookOpen,
  Zap,
  Star,
  ArrowRight,
  RefreshCw,
  CheckCircle,
  AlertCircle,
  Calendar,
  Users,
} from "lucide-react"
import { useToast } from "@/hooks/use-toast"

interface Recommendation {
  id: string
  type: "study-plan" | "topic-focus" | "practice" | "review" | "break"
  title: string
  description: string
  priority: "high" | "medium" | "low"
  estimatedTime: number
  difficulty: "easy" | "medium" | "hard"
  topics: string[]
  reasoning: string
  actionItems: string[]
  confidence: number
}

interface StudyPlan {
  id: string
  title: string
  description: string
  duration: string
  topics: string[]
  sessions: StudySession[]
  difficulty: "beginner" | "intermediate" | "advanced"
  estimatedCompletion: string
}

interface StudySession {
  id: string
  title: string
  duration: number
  type: "reading" | "practice" | "assessment" | "review"
  topics: string[]
  completed: boolean
}

const mockRecommendations: Recommendation[] = [
  {
    id: "1",
    type: "topic-focus",
    title: "Focus on Data Analysis Fundamentals",
    description:
      "Your recent assessments show room for improvement in data analysis concepts. Strengthening these foundations will boost your overall performance.",
    priority: "high",
    estimatedTime: 45,
    difficulty: "medium",
    topics: ["Data Analysis", "Statistics", "Visualization"],
    reasoning:
      "Based on your last 5 assessments, you scored 15% lower on data analysis questions compared to other topics.",
    actionItems: [
      "Review data cleaning techniques",
      "Practice statistical analysis methods",
      "Complete 3 data visualization exercises",
    ],
    confidence: 92,
  },
  {
    id: "2",
    type: "practice",
    title: "Take a Machine Learning Practice Quiz",
    description: "You've been performing well in ML theory. Test your knowledge with a comprehensive practice session.",
    priority: "medium",
    estimatedTime: 30,
    difficulty: "medium",
    topics: ["Machine Learning", "Algorithms"],
    reasoning: "Your ML scores have been consistently high (88% average). Practice will help maintain this momentum.",
    actionItems: [
      "Complete 15 ML multiple choice questions",
      "Solve 2 algorithm implementation problems",
      "Review any incorrect answers",
    ],
    confidence: 85,
  },
  {
    id: "3",
    type: "break",
    title: "Take a Strategic Study Break",
    description:
      "You've been studying intensively for 4 days. A short break will help consolidate your learning and prevent burnout.",
    priority: "medium",
    estimatedTime: 60,
    difficulty: "easy",
    topics: ["Wellness", "Recovery"],
    reasoning: "Your study intensity has been high with 3+ hours daily. Research shows breaks improve retention.",
    actionItems: [
      "Take a 30-minute walk or light exercise",
      "Practice mindfulness or meditation",
      "Get adequate sleep (7-8 hours)",
    ],
    confidence: 78,
  },
  {
    id: "4",
    type: "review",
    title: "Review Python Programming Concepts",
    description: "Revisit Python fundamentals to reinforce your understanding before moving to advanced topics.",
    priority: "low",
    estimatedTime: 25,
    difficulty: "easy",
    topics: ["Python", "Programming"],
    reasoning: "You completed Python basics 2 weeks ago. Spaced repetition will strengthen long-term retention.",
    actionItems: [
      "Review Python syntax and data structures",
      "Practice 5 coding exercises",
      "Create a quick reference cheat sheet",
    ],
    confidence: 71,
  },
]

const mockStudyPlans: StudyPlan[] = [
  {
    id: "1",
    title: "Data Science Mastery Path",
    description: "Comprehensive 4-week program covering statistics, machine learning, and data analysis",
    duration: "4 weeks",
    topics: ["Statistics", "Machine Learning", "Data Analysis", "Python"],
    difficulty: "intermediate",
    estimatedCompletion: "2024-02-15",
    sessions: [
      {
        id: "1",
        title: "Statistics Fundamentals",
        duration: 60,
        type: "reading",
        topics: ["Statistics"],
        completed: true,
      },
      {
        id: "2",
        title: "Probability Practice",
        duration: 45,
        type: "practice",
        topics: ["Statistics"],
        completed: true,
      },
      {
        id: "3",
        title: "ML Algorithms Overview",
        duration: 90,
        type: "reading",
        topics: ["Machine Learning"],
        completed: false,
      },
      {
        id: "4",
        title: "Supervised Learning Quiz",
        duration: 30,
        type: "assessment",
        topics: ["Machine Learning"],
        completed: false,
      },
    ],
  },
  {
    id: "2",
    title: "Python Programming Bootcamp",
    description: "Intensive 2-week Python course from basics to advanced concepts",
    duration: "2 weeks",
    topics: ["Python", "Programming", "Data Structures"],
    difficulty: "beginner",
    estimatedCompletion: "2024-02-01",
    sessions: [
      { id: "1", title: "Python Basics", duration: 45, type: "reading", topics: ["Python"], completed: true },
      { id: "2", title: "Control Structures", duration: 60, type: "practice", topics: ["Python"], completed: false },
      { id: "3", title: "Functions and Modules", duration: 75, type: "reading", topics: ["Python"], completed: false },
    ],
  },
]

export function StudyRecommendations() {
  const [activeTab, setActiveTab] = useState("recommendations")
  const [isGenerating, setIsGenerating] = useState(false)
  const [recommendations, setRecommendations] = useState<Recommendation[]>(mockRecommendations)
  const [studyPlans, setStudyPlans] = useState<StudyPlan[]>(mockStudyPlans)
  const [selectedPlan, setSelectedPlan] = useState<StudyPlan | null>(null)
  const { toast } = useToast()

  const refreshRecommendations = async () => {
    setIsGenerating(true)
    // Simulate AI processing
    await new Promise((resolve) => setTimeout(resolve, 2000))

    // Shuffle recommendations to simulate new AI insights
    const shuffled = [...mockRecommendations].sort(() => Math.random() - 0.5)
    setRecommendations(shuffled)
    setIsGenerating(false)

    toast({
      title: "Recommendations updated",
      description: "Fresh AI insights based on your latest activity.",
    })
  }

  const acceptRecommendation = (id: string) => {
    setRecommendations((prev) => prev.map((rec) => (rec.id === id ? { ...rec, priority: "low" as const } : rec)))
    toast({
      title: "Recommendation accepted",
      description: "Added to your study plan!",
    })
  }

  const dismissRecommendation = (id: string) => {
    setRecommendations((prev) => prev.filter((rec) => rec.id !== id))
    toast({
      title: "Recommendation dismissed",
      description: "We'll adjust future suggestions based on your preferences.",
    })
  }

  const getPriorityColor = (priority: string) => {
    switch (priority) {
      case "high":
        return "bg-red-100 text-red-800 dark:bg-red-900/20 dark:text-red-300"
      case "medium":
        return "bg-yellow-100 text-yellow-800 dark:bg-yellow-900/20 dark:text-yellow-300"
      case "low":
        return "bg-green-100 text-green-800 dark:bg-green-900/20 dark:text-green-300"
      default:
        return "bg-gray-100 text-gray-800 dark:bg-gray-900/20 dark:text-gray-300"
    }
  }

  const getDifficultyIcon = (difficulty: string) => {
    switch (difficulty) {
      case "easy":
        return <Star className="h-4 w-4 text-green-500" />
      case "medium":
        return <Star className="h-4 w-4 text-yellow-500" />
      case "hard":
        return <Star className="h-4 w-4 text-red-500" />
      default:
        return <Star className="h-4 w-4 text-gray-500" />
    }
  }

  const getTypeIcon = (type: string) => {
    switch (type) {
      case "study-plan":
        return <Calendar className="h-4 w-4" />
      case "topic-focus":
        return <Target className="h-4 w-4" />
      case "practice":
        return <Zap className="h-4 w-4" />
      case "review":
        return <BookOpen className="h-4 w-4" />
      case "break":
        return <Clock className="h-4 w-4" />
      default:
        return <Lightbulb className="h-4 w-4" />
    }
  }

  return (
    <div className="space-y-6">
      {/* Header */}
      <div className="flex flex-col sm:flex-row gap-4 justify-between items-start sm:items-center">
        <div>
          <h2 className="text-2xl font-bold text-gray-900 dark:text-white flex items-center gap-2">
            <Brain className="h-6 w-6 text-blue-600" />
            AI Study Recommendations
          </h2>
          <p className="text-gray-600 dark:text-gray-400">
            Personalized suggestions based on your learning patterns and performance
          </p>
        </div>
        <Button onClick={refreshRecommendations} disabled={isGenerating} variant="outline">
          <RefreshCw className={`h-4 w-4 mr-2 ${isGenerating ? "animate-spin" : ""}`} />
          {isGenerating ? "Generating..." : "Refresh"}
        </Button>
      </div>

      {/* AI Insights Summary */}
      <Card className="bg-gradient-to-r from-blue-50 to-purple-50 dark:from-blue-950/20 dark:to-purple-950/20 border-blue-200 dark:border-blue-800">
        <CardContent className="p-6">
          <div className="flex items-start gap-4">
            <div className="flex h-12 w-12 items-center justify-center rounded-full bg-blue-100 dark:bg-blue-900/20">
              <Brain className="h-6 w-6 text-blue-600" />
            </div>
            <div className="flex-1">
              <h3 className="font-semibold text-blue-900 dark:text-blue-100 mb-2">AI Analysis Summary</h3>
              <p className="text-blue-800 dark:text-blue-200 mb-3">
                Based on your recent activity, you're showing strong progress in Machine Learning concepts but could
                benefit from additional practice in Data Analysis fundamentals. Your study consistency is excellent with
                a 6-day streak!
              </p>
              <div className="flex flex-wrap gap-2">
                <Badge className="bg-blue-100 text-blue-800 dark:bg-blue-900/20 dark:text-blue-300">
                  Strong: ML Theory
                </Badge>
                <Badge className="bg-orange-100 text-orange-800 dark:bg-orange-900/20 dark:text-orange-300">
                  Focus: Data Analysis
                </Badge>
                <Badge className="bg-green-100 text-green-800 dark:bg-green-900/20 dark:text-green-300">
                  Streak: 6 days
                </Badge>
              </div>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Main Content */}
      <Tabs value={activeTab} onValueChange={setActiveTab} className="space-y-4">
        <TabsList className="grid w-full grid-cols-3">
          <TabsTrigger value="recommendations" className="flex items-center gap-2">
            <Lightbulb className="h-4 w-4" />
            Recommendations
          </TabsTrigger>
          <TabsTrigger value="study-plans" className="flex items-center gap-2">
            <Calendar className="h-4 w-4" />
            Study Plans
          </TabsTrigger>
          <TabsTrigger value="insights" className="flex items-center gap-2">
            <TrendingUp className="h-4 w-4" />
            Learning Insights
          </TabsTrigger>
        </TabsList>

        <TabsContent value="recommendations" className="space-y-4">
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-4">
            {recommendations.map((rec) => (
              <Card key={rec.id} className="relative">
                <CardHeader className="pb-3">
                  <div className="flex items-start justify-between">
                    <div className="flex items-center gap-2">
                      {getTypeIcon(rec.type)}
                      <CardTitle className="text-lg">{rec.title}</CardTitle>
                    </div>
                    <div className="flex items-center gap-2">
                      <Badge className={getPriorityColor(rec.priority)}>{rec.priority}</Badge>
                      {getDifficultyIcon(rec.difficulty)}
                    </div>
                  </div>
                  <CardDescription className="text-sm">{rec.description}</CardDescription>
                </CardHeader>
                <CardContent className="space-y-4">
                  {/* Metadata */}
                  <div className="flex items-center gap-4 text-sm text-gray-600 dark:text-gray-400">
                    <div className="flex items-center gap-1">
                      <Clock className="h-3 w-3" />
                      {rec.estimatedTime} min
                    </div>
                    <div className="flex items-center gap-1">
                      <Brain className="h-3 w-3" />
                      {rec.confidence}% confidence
                    </div>
                  </div>

                  {/* Topics */}
                  <div className="flex flex-wrap gap-1">
                    {rec.topics.map((topic, index) => (
                      <Badge key={index} variant="outline" className="text-xs">
                        {topic}
                      </Badge>
                    ))}
                  </div>

                  {/* Reasoning */}
                  <div className="p-3 rounded-lg bg-gray-50 dark:bg-gray-800/50">
                    <p className="text-sm font-medium mb-1">Why this recommendation?</p>
                    <p className="text-sm text-gray-600 dark:text-gray-400">{rec.reasoning}</p>
                  </div>

                  {/* Action Items */}
                  <div>
                    <p className="text-sm font-medium mb-2">Action Items:</p>
                    <ul className="space-y-1">
                      {rec.actionItems.map((item, index) => (
                        <li key={index} className="flex items-start gap-2 text-sm">
                          <CheckCircle className="h-3 w-3 text-green-500 mt-0.5 flex-shrink-0" />
                          {item}
                        </li>
                      ))}
                    </ul>
                  </div>

                  {/* Actions */}
                  <div className="flex gap-2 pt-2">
                    <Button size="sm" onClick={() => acceptRecommendation(rec.id)} className="flex-1">
                      <ArrowRight className="h-3 w-3 mr-1" />
                      Accept
                    </Button>
                    <Button size="sm" variant="outline" onClick={() => dismissRecommendation(rec.id)}>
                      Dismiss
                    </Button>
                  </div>
                </CardContent>
              </Card>
            ))}
          </div>
        </TabsContent>

        <TabsContent value="study-plans" className="space-y-4">
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-4">
            {studyPlans.map((plan) => {
              const completedSessions = plan.sessions.filter((s) => s.completed).length
              const totalSessions = plan.sessions.length
              const progress = (completedSessions / totalSessions) * 100

              return (
                <Card key={plan.id} className="cursor-pointer hover:shadow-md transition-shadow">
                  <CardHeader>
                    <div className="flex items-start justify-between">
                      <div>
                        <CardTitle className="flex items-center gap-2">
                          <Calendar className="h-5 w-5" />
                          {plan.title}
                        </CardTitle>
                        <CardDescription className="mt-1">{plan.description}</CardDescription>
                      </div>
                      <Badge variant="outline" className="capitalize">
                        {plan.difficulty}
                      </Badge>
                    </div>
                  </CardHeader>
                  <CardContent className="space-y-4">
                    {/* Progress */}
                    <div>
                      <div className="flex justify-between text-sm mb-1">
                        <span>Progress</span>
                        <span>
                          {completedSessions}/{totalSessions} sessions
                        </span>
                      </div>
                      <Progress value={progress} className="h-2" />
                    </div>

                    {/* Metadata */}
                    <div className="flex items-center gap-4 text-sm text-gray-600 dark:text-gray-400">
                      <div className="flex items-center gap-1">
                        <Clock className="h-3 w-3" />
                        {plan.duration}
                      </div>
                      <div className="flex items-center gap-1">
                        <Target className="h-3 w-3" />
                        {plan.estimatedCompletion}
                      </div>
                    </div>

                    {/* Topics */}
                    <div className="flex flex-wrap gap-1">
                      {plan.topics.map((topic, index) => (
                        <Badge key={index} variant="secondary" className="text-xs">
                          {topic}
                        </Badge>
                      ))}
                    </div>

                    {/* Recent Sessions */}
                    <div>
                      <p className="text-sm font-medium mb-2">Recent Sessions:</p>
                      <div className="space-y-1">
                        {plan.sessions.slice(0, 3).map((session) => (
                          <div key={session.id} className="flex items-center gap-2 text-sm">
                            {session.completed ? (
                              <CheckCircle className="h-3 w-3 text-green-500" />
                            ) : (
                              <div className="h-3 w-3 rounded-full border-2 border-gray-300" />
                            )}
                            <span className={session.completed ? "line-through text-gray-500" : ""}>
                              {session.title}
                            </span>
                            <span className="text-gray-400">({session.duration}min)</span>
                          </div>
                        ))}
                      </div>
                    </div>

                    <Button className="w-full" onClick={() => setSelectedPlan(plan)}>
                      {progress > 0 ? "Continue Plan" : "Start Plan"}
                    </Button>
                  </CardContent>
                </Card>
              )
            })}
          </div>
        </TabsContent>

        <TabsContent value="insights" className="space-y-4">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <Card>
              <CardHeader>
                <CardTitle className="flex items-center gap-2">
                  <TrendingUp className="h-5 w-5" />
                  Learning Patterns
                </CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="space-y-3">
                  <div className="flex items-start gap-3 p-3 rounded-lg bg-blue-50 dark:bg-blue-950/20">
                    <TrendingUp className="h-5 w-5 text-blue-600 mt-0.5" />
                    <div>
                      <p className="font-medium text-blue-800 dark:text-blue-200">Peak Performance</p>
                      <p className="text-sm text-blue-700 dark:text-blue-300">
                        You perform best between 9-11 AM with 92% average scores
                      </p>
                    </div>
                  </div>
                  <div className="flex items-start gap-3 p-3 rounded-lg bg-green-50 dark:bg-green-950/20">
                    <Clock className="h-5 w-5 text-green-600 mt-0.5" />
                    <div>
                      <p className="font-medium text-green-800 dark:text-green-200">Optimal Session Length</p>
                      <p className="text-sm text-green-700 dark:text-green-300">
                        45-minute sessions show highest retention rates for you
                      </p>
                    </div>
                  </div>
                  <div className="flex items-start gap-3 p-3 rounded-lg bg-purple-50 dark:bg-purple-950/20">
                    <Brain className="h-5 w-5 text-purple-600 mt-0.5" />
                    <div>
                      <p className="font-medium text-purple-800 dark:text-purple-200">Learning Style</p>
                      <p className="text-sm text-purple-700 dark:text-purple-300">
                        Visual learner - diagrams and charts boost comprehension by 23%
                      </p>
                    </div>
                  </div>
                </div>
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle className="flex items-center gap-2">
                  <Target className="h-5 w-5" />
                  Improvement Areas
                </CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="space-y-3">
                  <div className="flex items-start gap-3 p-3 rounded-lg bg-orange-50 dark:bg-orange-950/20">
                    <AlertCircle className="h-5 w-5 text-orange-600 mt-0.5" />
                    <div>
                      <p className="font-medium text-orange-800 dark:text-orange-200">Data Analysis</p>
                      <p className="text-sm text-orange-700 dark:text-orange-300">
                        15% below average - focus on statistical concepts
                      </p>
                    </div>
                  </div>
                  <div className="flex items-start gap-3 p-3 rounded-lg bg-yellow-50 dark:bg-yellow-950/20">
                    <Clock className="h-5 w-5 text-yellow-600 mt-0.5" />
                    <div>
                      <p className="font-medium text-yellow-800 dark:text-yellow-200">Time Management</p>
                      <p className="text-sm text-yellow-700 dark:text-yellow-300">
                        Often exceed time limits - practice speed techniques
                      </p>
                    </div>
                  </div>
                  <div className="flex items-start gap-3 p-3 rounded-lg bg-red-50 dark:bg-red-950/20">
                    <Target className="h-5 w-5 text-red-600 mt-0.5" />
                    <div>
                      <p className="font-medium text-red-800 dark:text-red-200">Complex Problems</p>
                      <p className="text-sm text-red-700 dark:text-red-300">
                        Multi-step problems need more practice and strategy
                      </p>
                    </div>
                  </div>
                </div>
              </CardContent>
            </Card>
          </div>

          {/* Personalized Tips */}
          <Card>
            <CardHeader>
              <CardTitle className="flex items-center gap-2">
                <Lightbulb className="h-5 w-5" />
                Personalized Study Tips
              </CardTitle>
            </CardHeader>
            <CardContent>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div className="text-center p-4 rounded-lg border">
                  <Users className="h-8 w-8 text-blue-600 mx-auto mb-2" />
                  <h4 className="font-medium mb-1">Study Groups</h4>
                  <p className="text-sm text-gray-600 dark:text-gray-400">
                    Join study groups for topics you find challenging
                  </p>
                </div>
                <div className="text-center p-4 rounded-lg border">
                  <BookOpen className="h-8 w-8 text-green-600 mx-auto mb-2" />
                  <h4 className="font-medium mb-1">Spaced Repetition</h4>
                  <p className="text-sm text-gray-600 dark:text-gray-400">
                    Review completed topics weekly to maintain retention
                  </p>
                </div>
                <div className="text-center p-4 rounded-lg border">
                  <Zap className="h-8 w-8 text-purple-600 mx-auto mb-2" />
                  <h4 className="font-medium mb-1">Active Recall</h4>
                  <p className="text-sm text-gray-600 dark:text-gray-400">
                    Test yourself frequently instead of passive reading
                  </p>
                </div>
              </div>
            </CardContent>
          </Card>
        </TabsContent>
      </Tabs>
    </div>
  )
}
