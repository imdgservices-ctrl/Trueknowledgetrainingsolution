import React, { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Calendar } from "@/components/ui/calendar";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { format } from "date-fns";
import { motion } from "framer-motion";

export default function TrueKnowledgeWebsite() {
  const [date, setDate] = useState(null);
  const [time, setTime] = useState("");
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    phone: "",
    lessonType: "",
  });Trueknowledge

  const availableTimes = [
    "9:00 AM",
    "10:00 AM",
    "11:00 AM",
    "1:00 PM",
    "2:00 PM",
    "3:00 PM",
    "6:00 PM",
    "7:00 PM",
  ];

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    const subject = "New Chess Lesson Booking Request";
    const body = `New Booking Details:%0D%0A
Name: ${formData.name}%0D%0A
Email: ${formData.email}%0D%0A
Phone: ${formData.phone}%0D%0A
Lesson Type: ${formData.lessonType}%0D%0A
Date: ${date ? format(date, "PPP") : "Not Selected"}%0D%0A
Time: ${time}`;

    window.location.href = `mailto:somfik.media@gmail.com?subject=${subject}\&body=${body}`;
  };

  return (
    <div className="min-h-screen bg-gray-50 p-6 grid gap-10">
      <motion.div
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.6 }}
        className="text-center"
      >
        <h1 className="text-4xl font-bold mb-2">True Knowledge Training Solutions</h1>
        <p className="text-lg text-gray-600">Professional 26‑Lesson Chess Program</p>
        <p className="mt-2 font-semibold">Call: 1 (639) 597-8592</p>
      </motion.div>

      {/* Pricing Section */}
      <div className="grid md:grid-cols-2 gap-6">
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6 text-center">
            <h2 className="text-2xl font-semibold mb-2">Online Program</h2>
            <p className="text-3xl font-bold mb-2">$910</p>
            <p>26 Complete Lessons</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6 text-center">
            <h2 className="text-2xl font-semibold mb-2">In‑Person Program</h2>
            <p className="text-3xl font-bold mb-2">$1040</p>
            <p>26 Complete Lessons</p>
          </CardContent>
        </Card>
      </div>

      {/* Booking Section */}
      <div className="grid md:grid-cols-2 gap-8">
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6">
            <h2 className="text-2xl font-semibold mb-4">Select Date</h2>
            <Calendar
              mode="single"
              selected={date}
              onSelect={setDate}
              className="rounded-xl border"
            />
            {date && (
              <p className="mt-4 font-medium">
                Selected Date: {format(date, "PPP")}
              </p>
            )}

            {date && (
              <div className="mt-4">
                <Label>Select Time</Label>
                <Select onValueChange={setTime}>
                  <SelectTrigger>
                    <SelectValue placeholder="Choose a time slot" />
                  </SelectTrigger>
                  <SelectContent>
                    {availableTimes.map((slot) => (
                      <SelectItem key={slot} value={slot}>
                        {slot}
                      </SelectItem>
                    ))}
                  </SelectContent>
                </Select>
              </div>
            )}
          </CardContent>
        </Card>

        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6">
            <h2 className="text-2xl font-semibold mb-4">Pre‑Book Appointment</h2>
            <form onSubmit={handleSubmit} className="grid gap-4">
              <div>
                <Label>Full Name</Label>
                <Input name="name" value={formData.name} onChange={handleChange} required />
              </div>

              <div>
                <Label>Email</Label>
                <Input type="email" name="email" value={formData.email} onChange={handleChange} required />
              </div>

              <div>
                <Label>Phone</Label>
                <Input name="phone" value={formData.phone} onChange={handleChange} required />
              </div>

              <div>
                <Label>Lesson Type</Label>
                <Input name="lessonType" placeholder="Online or In Person" value={formData.lessonType} onChange={handleChange} required />
              </div>

              <Button type="submit" className="mt-4 rounded-2xl">
                Submit Booking Request
              </Button>
            </form>
          </CardContent>
        </Card>
      </div>

      {/* Payment Section */}
      <Card className="rounded-2xl shadow-lg">
        <CardContent className="p-6 text-center">
          <h2 className="text-2xl font-semibold mb-4">Payment Options</h2>
          <p className="mb-4">Secure your spot after booking:</p>
          <div className="flex flex-col md:flex-row gap-4 justify-center">
            <Button
              className="rounded-2xl"
              onClick={() => window.open("https://buy.stripe.com/test_link_here", "_blank")}
            >
              Pay with Stripe
            </Button>
            <div className="text-left">
              <p className="font-semibold">E‑Transfer Instructions:</p>
              <p>Send payment to: <strong>somfik.media@gmail.com</strong></p>
              <p>Include your full name in the message field.</p>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Testimonials */}
      <div className="grid md:grid-cols-3 gap-6">
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-4">
            <p>"My child improved dramatically in just a few weeks!"</p>
            <p className="mt-2 font-semibold">– Parent</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-4">
            <p>"Clear, structured lessons that build real confidence."</p>
            <p className="mt-2 font-semibold">– Student</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-4">
            <p>"Professional and highly recommended for beginners."</p>
            <p className="mt-2 font-semibold">– Client</p>
          </CardContent>
        </Card>
      </div>

      {/* Deployment Instructions */}
      <Card className="rounded-2xl shadow-lg">
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">How to Deploy This Website</h2>
          <ol className="list-decimal pl-6 space-y-2 text-sm">
            <li>Create a free account at vercel.com</li>
            <li>Upload this project to GitHub</li>
            <li>Connect GitHub repository to Vercel</li>
            <li>Click Deploy – your site goes live instantly</li>
            <li>Optional: Purchase a custom domain and connect it in Vercel settings</li>
          </ol>
        </CardContent>
      </Card>

      <div className="text-center text-gray-500 text-sm mt-6">
        © {new Date().getFullYear()} True Knowledge Training Solutions. All rights reserved.
      </div>
    </div>
  );
}
