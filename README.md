# Heart-risk-predictor
A Next.js web app with a heart‑disease risk predictor UI using shadcn/ui components. Features a mock risk calculator and form validation. Ready for integration with a real ML model.
"use client";

import { useState } from "react";
import { 
  Card, 
  CardContent, 
  CardDescription, 
  CardFooter, 
  CardHeader, 
  CardTitle 
} from "@/components/ui/card";
import { 
  Select, 
  SelectContent, 
  SelectItem, 
  SelectTrigger, 
  SelectValue 
} from "@/components/ui/select";
import { 
  Input 
} from "@/components/ui/input";
import { 
  Label 
} from "@/components/ui/label";
import { 
  RadioGroup, 
  RadioGroupItem 
} from "@/components/ui/radio-group";
import { 
  Button 
} from "@/components/ui/button";
import { 
  Textarea 
} from "@/components/ui/textarea";
import { 
  Badge 
} from "@/components/ui/badge";
import { 
  Alert, 
  AlertDescription, 
  AlertTitle 
} from "@/components/ui/alert";
import { 
  Heart, 
  Info, 
  Shield 
} from "lucide-react";

// Type definitions
type ChestPainType = "asymptomatic" | "atypical_angina" | "non_anginal_pain" | "typical_angina";
type RestingECG = "normal" | "st_t_abnormality" | "lv_hypertrophy";
type STSlope = "upsloping" | "flat" | "downsloping";
type Thalassemia = "normal" | "fixed_defect" | "reversible_defect";

interface PatientData {
  age: number | null;
  gender: "male" | "female" | null;
  chestPainType: ChestPainType | null;
  restingBP: number | null;
  cholesterol: number | null;
  fastingBS: boolean | null;
  restingECG: RestingECG | null;
  maxHR: number | null;
  exerciseAngina: boolean | null;
  stDepression: number | null;
  stSlope: STSlope | null;
  majorVessels: number | null;
  thalassemia: Thalassemia | null;
}

interface PredictionResult {
  riskPercentage: number;
  riskLevel: "low" | "medium" | "high";
  recommendations: string[];
}

export default function HeartDiseasePredictor() {
  // Form state
  const [patientData, setPatientData] = useState<PatientData>({
    age: null,
    gender: null,
    chestPainType: null,
    restingBP: null,
    cholesterol: null,
    fastingBS: null,
    restingECG: null,
    maxHR: null,
    exerciseAngina: null,
    stDepression: null,
    stSlope: null,
    majorVessels: null,
    thalassemia: null,
  });

  // Results state
  const [predictionResult, setPredictionResult] = useState<PredictionResult | null>(null);
  const [isSubmitting, setIsSubmitting] = useState(false);

  // Handle input changes
  const handleInputChange = (field: keyof PatientData, value: any) => {
    setPatientData(prev => ({
      ...prev,
      [field]: value
    }));
  };

  // Handle number inputs with validation
  const handleNumberChange = (field: keyof PatientData, value: string, min: number, max: number) => {
    const numValue = value === "" ? null : Number(value);
    if (numValue === null || (numValue >= min && numValue <= max)) {
      handleInputChange(field, numValue);
    }
  };

  // Reset form
  const resetForm = () => {
    setPatientData({
      age: null,
      gender: null,
      chestPainType: null,
      restingBP: null,
      cholesterol: null,
      fastingBS: null,
      restingECG: null,
      maxHR: null,
      exerciseAngina: null,
      stDepression: null,
      stSlope: null,
      majorVessels: null,
      thalassemia: null,
    });
    setPredictionResult(null);
  };

  // Mock prediction algorithm
  const calculateRisk = (): PredictionResult => {
    // This is a simplified mock algorithm for demonstration purposes
    // In a real application, this would be replaced with a proper ML model
    
    let riskScore = 0;
    
    // Age factor
    if (patientData.age && patientData.age > 55) riskScore += 15;
    
    // Gender factor
    if (patientData.gender === "male") riskScore += 10;
    
    // Chest pain type
    if (patientData.chestPainType === "typical_angina") riskScore += 20;
    if (patientData.chestPainType === "atypical_angina") riskScore += 15;
    if (patientData.chestPainType === "non_anginal_pain") riskScore += 10;
    
    // Blood pressure
    if (patientData.restingBP && patientData.restingBP > 140) riskScore += 15;
    
    // Cholesterol
    if (patientData.cholesterol && patientData.cholesterol > 240) riskScore += 15;
    
    // Fasting blood sugar
    if (patientData.fastingBS) riskScore += 10;
    
    // ECG results
    if (patientData.restingECG === "st_t_abnormality") riskScore += 10;
    if (patientData.restingECG === "lv_hypertrophy") riskScore += 15;
    
    // Max heart rate
    if (patientData.maxHR && patientData.maxHR < 120) riskScore += 15;
    
    // Exercise angina
    if (patientData.exerciseAngina) riskScore += 20;
    
    // ST depression
    if (patientData.stDepression && patientData.stDepression > 2) riskScore += 20;
    
    // ST slope
    if (patientData.stSlope === "flat") riskScore += 15;
    if (patientData.stSlope === "downsloping") riskScore += 20;
    
    // Major vessels
    if (patientData.majorVessels && patientData.majorVessels > 0) riskScore += patientData.majorVessels * 15;
    
    // Thalassemia
    if (patientData.thalassemia === "fixed_defect") riskScore += 15;
    if (patientData.thalassemia === "reversible_defect") riskScore += 20;
    
    // Normalize to percentage (0-100)
    const riskPercentage = Math.min(100, Math.max(0, riskScore));
    
    // Determine risk level
    let riskLevel: "low" | "medium" | "high" = "low";
    if (riskPercentage >= 70) riskLevel = "high";
    else if (riskPercentage >= 40) riskLevel = "medium";
    
    // Recommendations based on risk factors
    const recommendations: string[] = [];
    if (riskLevel === "high") {
      recommendations.push("Immediate medical consultation recommended");
      recommendations.push("Consider cardiac stress testing");
      recommendations.push("Lifestyle modifications needed");
    } else if (riskLevel === "medium") {
      recommendations.push("Regular monitoring advised");
      recommendations.push("Consider preventive measures");
      recommendations.push("Follow-up in 6 months");
    } else {
      recommendations.push("Maintain healthy lifestyle");
      recommendations.push("Regular annual checkups");
      recommendations.push("Monitor blood pressure and cholesterol");
    }
    
    return {
      riskPercentage,
      riskLevel,
      recommendations
    };
  };

  // Handle form submission
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    setIsSubmitting(true);
    
    // Simulate processing time
    setTimeout(() => {
      const result = calculateRisk();
      setPredictionResult(result);
      setIsSubmitting(false);
    }, 800);
  };

  // Check if form is valid
  const isFormValid = () => {
    return Object.values(patientData).every(value => value !== null);
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-50 py-8 px-4">
      <div className="max-w-4xl mx-auto">
        <div className="text-center mb-8">
          <h1 className="text-3xl md:text-4xl font-bold text-gray-800 flex items-center justify-center gap-2">
            <Heart className="text-red-500" />
            Heart Disease Risk Predictor
          </h1>
          <p className="text-gray-600 mt-2">
            Assess patient cardiovascular risk based on clinical data
          </p>
        </div>

        <Card className="shadow-lg">
          <CardHeader>
            <CardTitle className="flex items-center gap-2">
              <Shield className="text-blue-500" />
              Patient Information
            </CardTitle>
            <CardDescription>
              Please fill in all patient details for accurate risk assessment
            </CardDescription>
          </CardHeader>
          
          <CardContent>
            <form onSubmit={handleSubmit} className="space-y-6">
              {/* Demographics Section */}
              <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div className="space-y-2">
                  <Label htmlFor="age">Age</Label>
                  <Input
                    id="age"
                    type="number"
                    min="18"
                    max="100"
                    value={patientData.age ?? ""}
                    onChange={(e) => handleNumberChange("age", e.target.value, 18, 100)}
                    placeholder="18-100"
                  />
                  <p className="text-xs text-gray-500">Patient's age in years</p>
                </div>
                
                <div className="space-y-2">
                  <Label>Gender</Label>
                  <RadioGroup 
                    value={patientData.gender ?? ""}
                    onValueChange={(value) => handleInputChange("gender", value as "male" | "female")}
                    className="flex space-x-4"
                  >
                    <div className="flex items-center space-x-2">
                      <RadioGroupItem value="male" id="male" />
                      <Label htmlFor="male">Male</Label>
                    </div>
                    <div className="flex items-center space-x-2">
                      <RadioGroupItem value="female" id="female" />
                      <Label htmlFor="female">Female</Label>
                    </div>
                  </RadioGroup>
                </div>
              </div>
              
              {/* Medical Metrics Section */}
              <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div className="space-y-2">
                  <Label>Chest Pain Type</Label>
                  <Select 
                    value={patientData.chestPainType ?? ""}
                    onValueChange={(value) => handleInputChange("chestPainType", value as ChestPainType)}
                  >
                    <SelectTrigger>
                      <SelectValue placeholder="Select type" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="typical_angina">Typical Angina</SelectItem>
                      <SelectItem value="atypical_angina">Atypical Angina</SelectItem>
                      <SelectItem value="non_anginal_pain">Non-Anginal Pain</SelectItem>
                      <SelectItem value="asymptomatic">Asymptomatic</SelectItem>
                    </SelectContent>
                  </Select>
                  <div className="flex items-start gap-1">
                    <Info className="h-4 w-4 text-gray-500 mt-0.5" />
                    <p className="text-xs text-gray-500">
                      Typical angina: Discomfort related to exertion
                    </p>
                  </div>
                </div>
                
                <div className="space-y-2">
                  <Label htmlFor="restingBP">Resting Blood Pressure</Label>
                  <Input
                    id="restingBP"
                    type="number"
                    min="90"
                    max="200"
                    value={patientData.restingBP ?? ""}
                    onChange={(e) => handleNumberChange("restingBP", e.target.value, 90, 200)}
                    placeholder="90-200 mmHg"
                  />
                  <p className="text-xs text-gray-500">In mmHg at hospital admission</p>
                </div>
                
                <div className="space-y-2">
                  <Label htmlFor="cholesterol">Cholesterol Level</Label>
                  <Input
                    id="cholesterol"
                    type="number"
                    min="100"
                    max="400"
                    value={patientData.cholesterol ?? ""}
                    onChange={(e) => handleNumberChange("cholesterol", e.target.value, 100, 400)}
                    placeholder="100-400 mg/dl"
                  />
                  <p className="text-xs text-gray-500">Serum cholesterol in mg/dl</p>
                </div>
                
                <div className="space-y-2">
                  <Label>Fasting Blood Sugar</Label>
                  <RadioGroup 
                    value={patientData.fastingBS === true ? "true" : patientData.fastingBS === false ? "false" : ""}
                    onValueChange={(value) => handleInputChange("fastingBS", value === "true")}
                    className="flex space-x-4"
                  >
                    <div className="flex items-center space-x-2">
                      <RadioGroupItem value="true" id="bs-true" />
                      <Label htmlFor="bs-true">&gt; 120 mg/dl</Label>
                    </div>
                    <div className="flex items-center space-x-2">
                      <RadioGroupItem value="false" id="bs-false" />
                      <Label htmlFor="bs-false">≤ 120 mg/dl</Label>
                    </div>
                  </RadioGroup>
                </div>
                
                <div className="space-y-2">
                  <Label>Resting ECG Results</Label>
                  <Select 
                    value={patientData.restingECG ?? ""}
                    onValueChange={(value) => handleInputChange("restingECG", value as RestingECG)}
                  >
                    <SelectTrigger>
                      <SelectValue placeholder="Select result" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="normal">Normal</SelectItem>
                      <SelectItem value="st_t_abnormality">ST-T Abnormality</SelectItem>
                      <SelectItem value="lv_hypertrophy">Left Ventricular Hypertrophy</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
                
                <div className="space-y-2">
                  <Label htmlFor="maxHR">Maximum Heart Rate</Label>
                  <Input
                    id="maxHR"
                    type="number"
                    min="60"
                    max="220"
                    value={patientData.maxHR ?? ""}
                    onChange={(e) => handleNumberChange("maxHR", e.target.value, 60, 220)}
                    placeholder="60-220 bpm"
                  />
                  <p className="text-xs text-gray-500">Achieved during exercise</p>
                </div>
                
                <div className="space-y-2">
                  <Label>Exercise Induced Angina</Label>
                  <RadioGroup 
                    value={patientData.exerciseAngina === true ? "true" : patientData.exerciseAngina === false ? "false" : ""}
                    onValueChange={(value) => handleInputChange("exerciseAngina", value === "true")}
                    className="flex space-x-4"
                  >
                    <div className="flex items-center space-x-2">
                      <RadioGroupItem value="true" id="angina-true" />
                      <Label htmlFor="angina-true">Yes</Label>
                    </div>
                    <div className="flex items-center space-x-2">
                      <RadioGroupItem value="false" id="angina-false" />
                      <Label htmlFor="angina-false">No</Label>
                    </div>
                  </RadioGroup>
                </div>
                
                <div className="space-y-2">
                  <Label htmlFor="stDepression">ST Depression</Label>
                  <Input
                    id="stDepression"
                    type="number"
                    min="0"
                    max="6.2"
                    step="0.1"
                    value={patientData.stDepression ?? ""}
                    onChange={(e) => handleNumberChange("stDepression", e.target.value, 0, 6.2)}
                    placeholder="0-6.2"
                  />
                  <p className="text-xs text-gray-500">Exercise relative to rest</p>
                </div>
                
                <div className="space-y-2">
                  <Label>ST Slope</Label>
                  <Select 
                    value={patientData.stSlope ?? ""}
                    onValueChange={(value) => handleInputChange("stSlope", value as STSlope)}
                  >
                    <SelectTrigger>
                      <SelectValue placeholder="Select slope" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="upsloping">Upsloping</SelectItem>
                      <SelectItem value="flat">Flat</SelectItem>
                      <SelectItem value="downsloping">Downsloping</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
                
                <div className="space-y-2">
                  <Label htmlFor="majorVessels">Major Vessels</Label>
                  <Input
                    id="majorVessels"
                    type="number"
                    min="0"
                    max="3"
                    value={patientData.majorVessels ?? ""}
                    onChange={(e) => handleNumberChange("majorVessels", e.target.value, 0, 3)}
                    placeholder="0-3"
                  />
                  <p className="text-xs text-gray-500">Colored by fluoroscopy</p>
                </div>
                
                <div className="space-y-2">
                  <Label>Thalassemia</Label>
                  <Select 
                    value={patientData.thalassemia ?? ""}
                    onValueChange={(value) => handleInputChange("thalassemia", value as Thalassemia)}
                  >
                    <SelectTrigger>
                      <SelectValue placeholder="Select type" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="normal">Normal</SelectItem>
                      <SelectItem value="fixed_defect">Fixed Defect</SelectItem>
                      <SelectItem value="reversible_defect">Reversible Defect</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
              </div>
              
              <div className="flex flex-wrap gap-3 pt-4">
                <Button 
                  type="submit" 
                  disabled={!isFormValid() || isSubmitting}
                  className="flex-1 min-w-[150px]"
                >
                  {isSubmitting ? "Calculating..." : "Predict Risk"}
                </Button>
                <Button 
                  type="button" 
                  variant="outline" 
                  onClick={resetForm}
                  className="flex-1 min-w-[150px]"
                >
                  Reset Form
                </Button>
              </div>
            </form>
          </CardContent>
        </Card>

        {/* Results Section */}
        {predictionResult && (
          <Card className="mt-8 shadow-lg border-0 bg-gradient-to-br from-white to-blue-50">
            <CardHeader>
              <CardTitle className="flex items-center gap-2">
                <Heart className={h-5 w-5 ${predictionResult.riskLevel === 'high' ? 'text-red-500' : predictionResult.riskLevel === 'medium' ? 'text-yellow-500' : 'text-green-500'}} />
                Prediction Results
              </CardTitle>
            </CardHeader>
            <CardContent className="space-y-6">
              <div className="text-center">
                <div className="relative inline-block">
                  <div className={`text-5xl font-bold ${
                    predictionResult.riskLevel === 'high' ? 'text-red-600' : 
                    predictionResult.riskLevel === 'medium' ? 'text-yellow-600' : 'text-green-600'
                  }`}>
                    {predictionResult.riskPercentage}%
                  </div>
                  <div className="absolute -bottom-6 left-0 right-0 text-sm text-gray-500">
                    Heart Disease Risk
                  </div>
                </div>
                
                <div className="mt-12">
                  <Badge 
                    className={`text-lg px-4 py-2 ${
                      predictionResult.riskLevel === 'high' ? 'bg-red-100 text-red-800' : 
                      predictionResult.riskLevel === 'medium' ? 'bg-yellow-100 text-yellow-800' : 'bg-green-100 text-green-800'
                    }`}
                  >
                    {predictionResult.riskLevel === 'high' ? 'High Risk' : 
                     predictionResult.riskLevel === 'medium' ? 'Moderate Risk' : 'Low Risk'}
                  </Badge>
                </div>
              </div>
              
              <Alert className={predictionResult.riskLevel === 'high' ? 'border-red-200 bg-red-50' : 
                               predictionResult.riskLevel === 'medium' ? 'border-yellow-200 bg-yellow-50' : 'border-green-200 bg-green-50'}>
                <AlertTitle className="flex items-center gap-2">
                  {predictionResult.riskLevel === 'high' ? 'High Risk' : 
                   predictionResult.riskLevel === 'medium' ? 'Moderate Risk' : 'Low Risk'}
                </AlertTitle>
                <AlertDescription>
                  Based on the provided patient data, the calculated risk of heart disease is {predictionResult.riskPercentage}%. 
                  {predictionResult.riskLevel === 'high' && ' Immediate medical attention is recommended.'}
                  {predictionResult.riskLevel === 'medium' && ' Further evaluation is advised.'}
                </AlertDescription>
              </Alert>
              
              <div>
                <h3 className="font-semibold text-gray-800 mb-2">Recommendations</h3>
                <ul className="space-y-2">
                  {predictionResult.recommendations.map((rec, index) => (
                    <li key={index} className="flex items-start gap-2">
                      <div className={`h-2 w-2 rounded-full mt-2 ${
                        predictionResult.riskLevel === 'high' ? 'bg-red-500' : 
                        predictionResult.riskLevel === 'medium' ? 'bg-yellow-500' : 'bg-green-500'
                      }`}></div>
                      <span>{rec}</span>
                    </li>
                  ))}
                </ul>
              </div>
              
              <div className="pt-4">
                <Label>Notes for Healthcare Provider</Label>
                <Textarea 
                  placeholder="Add any additional notes or observations..." 
                  className="mt-2"
                />
              </div>
            </CardContent>
            <CardFooter className="flex justify-end">
              <Button variant="outline" onClick={resetForm}>
                Assess Another Patient
              </Button>
            </CardFooter>
          </Card>
        )}
        
        {/* Disclaimer */}
        <div className="mt-8 text-center text-sm text-gray-500">
          <p>This tool provides preliminary risk assessment only. Clinical evaluation by a qualified healthcare professional is required for diagnosis.</p>
        </div>
      </div>
    </div>
  );
}
