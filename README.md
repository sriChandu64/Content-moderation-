import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

export default function ContentModerationDashboard() {
  return (
    <div className="p-6 grid grid-cols-1 gap-6">
      {/* Top Navigation */}
      <div className="flex justify-between items-center border-b pb-4">
        <h1 className="text-2xl font-bold">Guardian AI - Content Moderation Dashboard</h1>
        <div className="flex gap-4 items-center">
          <input
            type="text"
            placeholder="Search flagged content..."
            className="border rounded-lg px-3 py-2 text-sm"
          />
          <Button variant="outline">Notifications</Button>
          <Button>Profile</Button>
        </div>
      </div>

      {/* Four Moderation Panels Side by Side */}
      <div className="grid grid-cols-4 gap-4">
        {/* Text Moderation */}
        <Card className="shadow-xl rounded-2xl">
          <CardHeader>
            <CardTitle>Text Moderation</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <div className="border p-3 rounded-lg bg-gray-50">
              <p className="text-sm">“This is a flagged toxic comment!”</p>
              <p className="text-xs text-red-500">Hate Speech - Severity: High</p>
              <div className="flex gap-2 mt-2">
                <Button size="sm">Approve</Button>
                <Button size="sm" variant="destructive">Remove</Button>
                <Button size="sm" variant="outline">Escalate</Button>
              </div>
            </div>
          </CardContent>
        </Card>

        {/* Image Moderation */}
        <Card className="shadow-xl rounded-2xl">
          <CardHeader>
            <CardTitle>Image Moderation</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <div className="border p-3 rounded-lg bg-gray-50 flex flex-col items-center">
              <div className="w-32 h-32 bg-gray-300 rounded-lg mb-2">Image</div>
              <p className="text-xs text-red-500">NSFW Detected - Severity: Medium</p>
              <div className="flex gap-2 mt-2">
                <Button size="sm">Approve</Button>
                <Button size="sm" variant="destructive">Remove</Button>
                <Button size="sm" variant="outline">Blur</Button>
              </div>
            </div>
          </CardContent>
        </Card>

        {/* Video Moderation */}
        <Card className="shadow-xl rounded-2xl">
          <CardHeader>
            <CardTitle>Video Moderation</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <div className="border p-3 rounded-lg bg-gray-50 flex flex-col items-center">
              <div className="w-32 h-20 bg-gray-300 rounded-lg mb-2">Video</div>
              <p className="text-xs text-orange-500">Violence Detected - Severity: High</p>
              <div className="flex gap-2 mt-2">
                <Button size="sm">Approve</Button>
                <Button size="sm" variant="destructive">Remove</Button>
                <Button size="sm" variant="outline">Escalate</Button>
              </div>
            </div>
          </CardContent>
        </Card>

        {/* Audio Moderation */}
        <Card className="shadow-xl rounded-2xl">
          <CardHeader>
            <CardTitle>Audio Moderation</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <div className="border p-3 rounded-lg bg-gray-50 flex flex-col items-center">
              <div className="w-40 h-12 bg-gray-300 rounded-lg mb-2">Waveform</div>
              <p className="text-xs text-red-500">Explicit Content - Severity: Medium</p>
              <div className="flex gap-2 mt-2">
                <Button size="sm">Approve</Button>
                <Button size="sm" variant="destructive">Remove</Button>
                <Button size="sm" variant="outline">Escalate</Button>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>

      {/* Sidebar & Analytics */}
      <div className="border-t pt-4 grid grid-cols-3 gap-6 mt-6">
        <div className="col-span-2">
          <h2 className="text-lg font-semibold mb-2">Moderator Actions Log</h2>
          <ul className="text-sm space-y-2">
            <li>✅ Text comment removed by Moderator A</li>
            <li>🚩 Image escalated to Compliance Team</li>
            <li>✅ Video approved by Moderator B</li>
          </ul>
        </div>
        <div>
          <h2 className="text-lg font-semibold mb-2">Analytics Snapshot</h2>
          <p className="text-sm">🚩 1,250 cases today</p>
          <p className="text-sm">✅ 820 resolved</p>
          <p className="text-sm">⏳ 430 pending</p>
          <Button className="mt-3 w-full">Export Report</Button>
        </div>
      </div>
    </div>
  );
}


I’ve updated the Content Moderation Dashboard UI so that Text, Image, Video, and Audio moderation panels are displayed side by side in a 4-column layout.

Do you want me to continue with the next feature UI (Policy Enforcement Center) in the same structured design style?

