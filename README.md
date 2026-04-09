import React, { useEffect, useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Search, Store, Users, Printer, Plus, FileImage, FileText, Phone, MapPin, CreditCard, ReceiptText } from "lucide-react";

const STORAGE_KEY = "apex-crm-v6";

const sampleData = {
  shops: [
    {
      id: "shop-1",
      name: "ร้าน Monli Mobile",
      phone: "082-992-6073",
      address: "ห้วยขวาง กรุงเทพฯ",
      ownerName: "สมชาย ใจดี",
      ownerIdCardImage: "",
      contractImage: "",
      note: "ร้านคู่ค้าหลัก",
      createdAt: new Date().toISOString(),
    },
    {
      id: "shop-2",
      name: "ร้าน Happy Phone",
      phone: "089-123-4567",
      address: "ลาดพร้าว กรุงเทพฯ",
      ownerName: "สุนิสา รุ่งเรือง",
      ownerIdCardImage: "",
      contractImage: "",
      note: "ส่งสัญญาครบ",
      createdAt: new Date().toISOString(),
    },
  ],
  customers: [
    {
      id: "cus-1",
      fullName: "นางสาวกัลยา อุ่นใจ",
      phone: "0812345678",
      address: "รัชดา กรุงเทพฯ",
      product: "iPhone 15",
      contractNo: "APX-250401",
      shopId: "shop-1",
      nationalIdImage: "",
      contractImage: "",
      note: "ลูกค้าผ่อนปกติ",
      slips: [
        {
          id: "slip-1",
          date: "2026-04-01",
          amount: "2500",
          note: "งวดที่ 1",
          image: "",
        },
      ],
      createdAt: new Date().toISOString(),
    },
    {
      id: "cus-2",
      fullName: "นายธีรภัทร แสงทอง",
      phone: "0899988877",
      address: "บางกะปิ กรุงเทพฯ",
      product: "Samsung S24",
      contractNo: "APX-250402",
      shopId: "shop-1",
      nationalIdImage: "",
      contractImage: "",
      note: "รอแนบสลิปเพิ่ม",
      slips: [],
      createdAt: new Date().toISOString(),
    },
  ],
};

function uid(prefix = "id") {
  return `${prefix}-${Math.random().toString(36).slice(2, 9)}`;
}

function fileToDataUrl(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result);
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}

function StatCard({ title, value, icon: Icon, hint }) {
  return (
    <Card className="rounded-3xl border-0 shadow-md bg-white/90">
      <CardContent className="p-5 flex items-center justify-between">
        <div>
          <div className="text-sm text-slate-500">{title}</div>
          <div className="text-2xl font-bold text-slate-800 mt-1">{value}</div>
          {hint ? <div className="text-xs text-slate-400 mt-1">{hint}</div> : null}
        </div>
        <div className="w-12 h-12 rounded-2xl bg-pink-100 flex items-center justify-center text-pink-600">
          <Icon className="w-6 h-6" />
        </div>
      </CardContent>
    </Card>
  );
}

function ImageUpload({ label, onChange, preview }) {
  return (
    <div className="space-y-2">
      <div className="text-sm font-medium text-slate-700">{label}</div>
      <label className="block border-2 border-dashed border-pink-200 rounded-2xl p-4 bg-pink-50/60 cursor-pointer hover:bg-pink-50 transition">
        <input
          type="file"
          accept="image/*"
          className="hidden"
          onChange={async (e) => {
            const file = e.target.files?.[0];
            if (!file) return;
            const dataUrl = await fileToDataUrl(file);
            onChange(dataUrl);
          }}
        />
        <div className="flex items-center gap-2 text-sm text-slate-600">
          <FileImage className="w-4 h-4 text-pink-500" />
          อัปโหลดรูป
        </div>
      </label>
      {preview ? (
        <img src={preview} alt={label} className="w-full max-h-48 object-contain rounded-2xl border bg-white" />
      ) : null}
    </div>
  );
}

function PrintView({ customer, shop, onClose }) {
  return (
    <DialogContent className="max-w-5xl max-h-[90vh] overflow-y-auto">
      <DialogHeader>
        <DialogTitle>พิมพ์ข้อมูลลูกค้า</DialogTitle>
      </DialogHeader>
      <div id="print-area" className="bg-white p-6 rounded-2xl space-y-6">
        <div className="border-b pb-4">
          <h2 className="text-2xl font-bold text-slate-800">บริษัท เอเพ็ค ดิจิตอล จำกัด</h2>
          <div className="text-slate-500">แบบฟอร์มข้อมูลลูกค้า / เอกสารประกอบ</div>
        </div>

        <div className="grid md:grid-cols-2 gap-4 text-sm">
          <div className="space-y-2">
            <div><b>ชื่อลูกค้า:</b> {customer.fullName}</div>
            <div><b>เบอร์โทร:</b> {customer.phone}</div>
            <div><b>ที่อยู่:</b> {customer.address}</div>
            <div><b>สินค้า:</b> {customer.product || "-"}</div>
            <div><b>เลขสัญญา:</b> {customer.contractNo || "-"}</div>
          </div>
          <div className="space-y-2">
            <div><b>ร้านค้า:</b> {shop?.name || "-"}</div>
            <div><b>เบอร์ร้าน:</b> {shop?.phone || "-"}</div>
            <div><b>ที่อยู่ร้าน:</b> {shop?.address || "-"}</div>
            <div><b>เจ้าของร้าน:</b> {shop?.ownerName || "-"}</div>
            <div><b>หมายเหตุ:</b> {customer.note || "-"}</div>
          </div>
        </div>

        <div className="grid md:grid-cols-2 gap-4">
          <div>
            <div className="font-semibold mb-2">รูปบัตรประชาชนลูกค้า</div>
            {customer.nationalIdImage ? (
              <img src={customer.nationalIdImage} className="w-full rounded-xl border" />
            ) : (
              <div className="border rounded-xl p-6 text-slate-400">ยังไม่มีรูป</div>
            )}
          </div>
          <div>
            <div className="font-semibold mb-2">รูปสัญญาลูกค้า</div>
            {customer.contractImage ? (
              <img src={customer.contractImage} className="w-full rounded-xl border" />
            ) : (
              <div className="border rounded-xl p-6 text-slate-400">ยังไม่มีรูป</div>
            )}
          </div>
        </div>

        <div>
          <div className="font-semibold mb-3">หลักฐานการโอนเงิน</div>
          <div className="space-y-4">
            {customer.slips.length ? customer.slips.map((slip, idx) => (
              <div key={slip.id} className="border rounded-2xl p-4">
                <div className="grid md:grid-cols-2 gap-4">
                  <div className="space-y-2 text-sm">
                    <div><b>รายการที่:</b> {idx + 1}</div>
                    <div><b>วันที่:</b> {slip.date || "-"}</div>
                    <div><b>จำนวนเงิน:</b> {slip.amount || "-"}</div>
                    <div><b>หมายเหตุ:</b> {slip.note || "-"}</div>
                  </div>
                  <div>
                    {slip.image ? (
                      <img src={slip.image} className="w-full rounded-xl border" />
                    ) : (
                      <div className="border rounded-xl p-6 text-slate-400">ยังไม่มีรูปสลิป</div>
                    )}
                  </div>
                </div>
              </div>
            )) : <div className="text-slate-400">ยังไม่มีสลิป</div>}
          </div>
        </div>
      </div>
      <div className="flex justify-end gap-2">
        <Button variant="outline" onClick={onClose}>ปิด</Button>
        <Button
          className="rounded-2xl bg-green-500 hover:bg-green-600"
          onClick={() => window.print()}
        >
          <Printer className="w-4 h-4 mr-2" /> ปริ้น
        </Button>
      </div>
    </DialogContent>
  );
}

export default function CustomerApp() {
  const [tab, setTab] = useState("dashboard");
  const [data, setData] = useState(sampleData);
  const [search, setSearch] = useState("");
  const [selectedShopId, setSelectedShopId] = useState("all");
  const [printCustomer, setPrintCustomer] = useState(null);

  const [shopForm, setShopForm] = useState({
    name: "",
    phone: "",
    address: "",
    ownerName: "",
    ownerIdCardImage: "",
    contractImage: "",
    note: "",
  });

  const [customerForm, setCustomerForm] = useState({
    fullName: "",
    phone: "",
    address: "",
    product: "",
    contractNo: "",
    shopId: "",
    nationalIdImage: "",
    contractImage: "",
    note: "",
  });

  const [slipForm, setSlipForm] = useState({
    customerId: "",
    date: "",
    amount: "",
    note: "",
    image: "",
  });

  useEffect(() => {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      try {
        setData(JSON.parse(saved));
      } catch {
        setData(sampleData);
      }
    }
  }, []);

  useEffect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
  }, [data]);

  const shops = data.shops;
  const customers = data.customers;

  const filteredCustomers = useMemo(() => {
    return customers.filter((c) => {
      const q = search.trim().toLowerCase();
      const matchSearch = !q || c.fullName.toLowerCase().includes(q) || c.phone.includes(q) || (c.contractNo || "").toLowerCase().includes(q);
      const matchShop = selectedShopId === "all" ? true : c.shopId === selectedShopId;
      return matchSearch && matchShop;
    });
  }, [customers, search, selectedShopId]);

  const customersByShop = useMemo(() => {
    const map = {};
    for (const s of shops) map[s.id] = customers.filter((c) => c.shopId === s.id);
    return map;
  }, [shops, customers]);

  const addShop = () => {
    if (!shopForm.name.trim()) return;
    setData((prev) => ({
      ...prev,
      shops: [...prev.shops, { id: uid("shop"), createdAt: new Date().toISOString(), ...shopForm }],
    }));
    setShopForm({ name: "", phone: "", address: "", ownerName: "", ownerIdCardImage: "", contractImage: "", note: "" });
    setTab("shops");
  };

  const addCustomer = () => {
    if (!customerForm.fullName.trim()) return;
    setData((prev) => ({
      ...prev,
      customers: [...prev.customers, { id: uid("cus"), createdAt: new Date().toISOString(), slips: [], ...customerForm }],
    }));
    setCustomerForm({ fullName: "", phone: "", address: "", product: "", contractNo: "", shopId: "", nationalIdImage: "", contractImage: "", note: "" });
    setTab("customers");
  };

  const addSlip = () => {
    if (!slipForm.customerId) return;
    setData((prev) => ({
      ...prev,
      customers: prev.customers.map((c) =>
        c.id === slipForm.customerId
          ? { ...c, slips: [...c.slips, { id: uid("slip"), ...slipForm }] }
          : c
      ),
    }));
    setSlipForm({ customerId: "", date: "", amount: "", note: "", image: "" });
    setTab("customers");
  };

  const getShop = (shopId) => shops.find((s) => s.id === shopId);

  const selectedShop = selectedShopId === "all" ? null : getShop(selectedShopId);

  return (
    <div className="min-h-screen bg-gradient-to-br from-pink-100 via-rose-50 to-green-100 p-4 md:p-8">
      <div className="max-w-7xl mx-auto space-y-6">
        <div className="bg-white/80 backdrop-blur rounded-3xl shadow-lg p-6 border border-pink-100">
          <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
            <div>
              <h1 className="text-3xl md:text-4xl font-black text-slate-800">💖 APEX CRM</h1>
              <p className="text-slate-500 mt-1">ระบบลูกค้า + ร้านค้า + เอกสาร + สลิปโอนเงิน</p>
            </div>
            <div className="flex gap-2 flex-wrap">
              <Badge className="bg-pink-500 hover:bg-pink-500 rounded-full px-4 py-1">Production Preview</Badge>
              <Badge className="bg-green-500 hover:bg-green-500 rounded-full px-4 py-1">ค้นหาได้ตลอดเวลา</Badge>
            </div>
          </div>
        </div>

        <div className="grid md:grid-cols-3 gap-4">
          <StatCard title="ร้านค้าทั้งหมด" value={shops.length} icon={Store} hint="ดูรายละเอียดแต่ละร้านได้" />
          <StatCard title="ลูกค้าทั้งหมด" value={customers.length} icon={Users} hint="ค้นหาด้วยชื่อหรือเบอร์" />
          <StatCard title="สลิปทั้งหมด" value={customers.reduce((sum, c) => sum + c.slips.length, 0)} icon={ReceiptText} hint="เก็บแนบได้หลายครั้ง" />
        </div>

        <Tabs value={tab} onValueChange={setTab} className="space-y-4">
          <TabsList className="grid grid-cols-5 rounded-2xl bg-white shadow p-1 h-auto">
            <TabsTrigger value="dashboard" className="rounded-2xl">แดชบอร์ด</TabsTrigger>
            <TabsTrigger value="shops" className="rounded-2xl">ร้านค้า</TabsTrigger>
            <TabsTrigger value="customers" className="rounded-2xl">ลูกค้า</TabsTrigger>
            <TabsTrigger value="addShop" className="rounded-2xl">เพิ่มร้าน</TabsTrigger>
            <TabsTrigger value="addCustomer" className="rounded-2xl">เพิ่มลูกค้า</TabsTrigger>
          </TabsList>

          <TabsContent value="dashboard">
            <Card className="rounded-3xl border-0 shadow-md">
              <CardHeader>
                <CardTitle>ภาพรวมระบบ</CardTitle>
              </CardHeader>
              <CardContent className="grid lg:grid-cols-2 gap-4">
                {shops.map((shop) => (
                  <button
                    key={shop.id}
                    onClick={() => {
                      setSelectedShopId(shop.id);
                      setTab("shops");
                    }}
                    className="text-left border rounded-3xl p-5 hover:shadow-md transition bg-gradient-to-r from-white to-green-50"
                  >
                    <div className="flex items-center justify-between gap-3">
                      <div>
                        <div className="font-bold text-lg text-slate-800">{shop.name}</div>
                        <div className="text-sm text-slate-500 mt-1">{shop.address || "-"}</div>
                      </div>
                      <Badge className="rounded-full bg-green-500">{customersByShop[shop.id]?.length || 0} คน</Badge>
                    </div>
                  </button>
                ))}
              </CardContent>
            </Card>
          </TabsContent>

          <TabsContent value="shops" className="space-y-4">
            <Card className="rounded-3xl border-0 shadow-md">
              <CardContent className="p-5 flex flex-col md:flex-row gap-3 md:items-center md:justify-between">
                <div className="flex items-center gap-2 text-slate-700 font-semibold">
                  <Store className="w-5 h-5 text-green-600" /> รายการร้านค้า
                </div>
                <div className="w-full md:w-72">
                  <Select value={selectedShopId} onValueChange={setSelectedShopId}>
                    <SelectTrigger className="rounded-2xl">
                      <SelectValue placeholder="เลือกร้าน" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="all">ทุกร้าน</SelectItem>
                      {shops.map((s) => (
                        <SelectItem key={s.id} value={s.id}>{s.name}</SelectItem>
                      ))}
                    </SelectContent>
                  </Select>
                </div>
              </CardContent>
            </Card>

            {(selectedShop ? [selectedShop] : shops).map((shop) => (
              <Card key={shop.id} className="rounded-3xl border-0 shadow-md overflow-hidden">
                <CardContent className="p-6 space-y-5">
                  <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
                    <div>
                      <div className="text-2xl font-bold text-slate-800">{shop.name}</div>
                      <div className="text-slate-500 mt-1 flex flex-wrap gap-4 text-sm">
                        <span className="flex items-center gap-1"><Phone className="w-4 h-4" /> {shop.phone || "-"}</span>
                        <span className="flex items-center gap-1"><MapPin className="w-4 h-4" /> {shop.address || "-"}</span>
                      </div>
                    </div>
                    <Badge className="rounded-full bg-pink-500 text-white px-4 py-1">ลูกค้า {customersByShop[shop.id]?.length || 0} คน</Badge>
                  </div>

                  <div className="grid md:grid-cols-2 gap-4">
                    <div className="space-y-2">
                      <div className="font-semibold text-slate-700">เจ้าของร้าน</div>
                      <div className="text-sm text-slate-600">{shop.ownerName || "-"}</div>
                      {shop.ownerIdCardImage ? <img src={shop.ownerIdCardImage} className="rounded-2xl border max-h-64 object-contain bg-white w-full" /> : <div className="rounded-2xl border p-6 text-slate-400">ยังไม่มีรูปบัตรประชาชนร้าน</div>}
                    </div>
                    <div className="space-y-2">
                      <div className="font-semibold text-slate-700">สัญญาร้านค้า</div>
                      {shop.contractImage ? <img src={shop.contractImage} className="rounded-2xl border max-h-64 object-contain bg-white w-full" /> : <div className="rounded-2xl border p-6 text-slate-400">ยังไม่มีรูปสัญญาร้าน</div>}
                    </div>
                  </div>

                  <div>
                    <div className="font-semibold text-slate-700 mb-3">ลูกค้าในร้านนี้</div>
                    <div className="grid lg:grid-cols-2 gap-3">
                      {(customersByShop[shop.id] || []).length ? (customersByShop[shop.id] || []).map((customer) => (
                        <div key={customer.id} className="border rounded-2xl p-4 bg-slate-50">
                          <div className="font-bold text-slate-800">{customer.fullName}</div>
                          <div className="text-sm text-slate-500 mt-1">{customer.phone}</div>
                          <div className="text-sm text-slate-500">{customer.product || "-"}</div>
                          <div className="flex gap-2 mt-3">
                            <Button size="sm" className="rounded-xl bg-green-500 hover:bg-green-600" onClick={() => setPrintCustomer(customer)}>ดู/ปริ้น</Button>
                          </div>
                        </div>
                      )) : <div className="text-slate-400">ยังไม่มีลูกค้าในร้านนี้</div>}
                    </div>
                  </div>
                </CardContent>
              </Card>
            ))}
          </TabsContent>

          <TabsContent value="customers" className="space-y-4">
            <Card className="rounded-3xl border-0 shadow-md">
              <CardContent className="p-5 grid md:grid-cols-3 gap-3">
                <div className="md:col-span-2 relative">
                  <Search className="w-4 h-4 absolute left-4 top-1/2 -translate-y-1/2 text-slate-400" />
                  <Input value={search} onChange={(e) => setSearch(e.target.value)} placeholder="ค้นหาชื่อ / เบอร์ / เลขสัญญา" className="pl-10 rounded-2xl" />
                </div>
                <Select value={selectedShopId} onValueChange={setSelectedShopId}>
                  <SelectTrigger className="rounded-2xl">
                    <SelectValue placeholder="เลือกร้าน" />
                  </SelectTrigger>
                  <SelectContent>
                    <SelectItem value="all">ทุกร้าน</SelectItem>
                    {shops.map((s) => (
                      <SelectItem key={s.id} value={s.id}>{s.name}</SelectItem>
                    ))}
                  </SelectContent>
                </Select>
              </CardContent>
            </Card>

            <div className="grid xl:grid-cols-2 gap-4">
              {filteredCustomers.map((customer) => {
                const shop = getShop(customer.shopId);
                return (
                  <Card key={customer.id} className="rounded-3xl border-0 shadow-md overflow-hidden">
                    <CardContent className="p-5 space-y-4">
                      <div className="flex items-start justify-between gap-3">
                        <div>
                          <div className="text-xl font-bold text-slate-800">{customer.fullName}</div>
                          <div className="text-sm text-slate-500 mt-1 flex flex-wrap gap-3">
                            <span className="flex items-center gap-1"><Phone className="w-4 h-4" /> {customer.phone}</span>
                            <span className="flex items-center gap-1"><Store className="w-4 h-4" /> {shop?.name || "-"}</span>
                          </div>
                        </div>
                        <Badge className="rounded-full bg-pink-500">{customer.slips.length} สลิป</Badge>
                      </div>

                      <div className="grid md:grid-cols-2 gap-3 text-sm">
                        <div><b>ที่อยู่:</b> {customer.address || "-"}</div>
                        <div><b>สินค้า:</b> {customer.product || "-"}</div>
                        <div><b>เลขสัญญา:</b> {customer.contractNo || "-"}</div>
                        <div><b>หมายเหตุ:</b> {customer.note || "-"}</div>
                      </div>

                      <div className="grid md:grid-cols-2 gap-3">
                        <div className="border rounded-2xl p-3 bg-pink-50/50">
                          <div className="font-medium text-sm mb-2">บัตรประชาชนลูกค้า</div>
                          {customer.nationalIdImage ? <img src={customer.nationalIdImage} className="w-full h-36 object-contain rounded-xl bg-white border" /> : <div className="text-slate-400 text-sm">ยังไม่มีรูป</div>}
                        </div>
                        <div className="border rounded-2xl p-3 bg-green-50/50">
                          <div className="font-medium text-sm mb-2">สัญญาลูกค้า</div>
                          {customer.contractImage ? <img src={customer.contractImage} className="w-full h-36 object-contain rounded-xl bg-white border" /> : <div className="text-slate-400 text-sm">ยังไม่มีรูป</div>}
                        </div>
                      </div>

                      <div>
                        <div className="font-semibold text-slate-700 mb-2">สลิปล่าสุด</div>
                        <div className="space-y-2">
                          {customer.slips.length ? customer.slips.slice().reverse().slice(0, 2).map((slip) => (
                            <div key={slip.id} className="border rounded-2xl p-3 text-sm bg-slate-50">
                              <div><b>วันที่:</b> {slip.date || "-"}</div>
                              <div><b>จำนวนเงิน:</b> {slip.amount || "-"}</div>
                              <div><b>หมายเหตุ:</b> {slip.note || "-"}</div>
                            </div>
                          )) : <div className="text-slate-400 text-sm">ยังไม่มีสลิป</div>}
                        </div>
                      </div>

                      <div className="flex gap-2 flex-wrap">
                        <Dialog open={printCustomer?.id === customer.id} onOpenChange={(open) => !open && setPrintCustomer(null)}>
                          <DialogTrigger asChild>
                            <Button className="rounded-2xl bg-green-500 hover:bg-green-600" onClick={() => setPrintCustomer(customer)}>
                              <Printer className="w-4 h-4 mr-2" /> ดู/ปริ้น
                            </Button>
                          </DialogTrigger>
                          {printCustomer?.id === customer.id ? <PrintView customer={customer} shop={shop} onClose={() => setPrintCustomer(null)} /> : null}
                        </Dialog>
                      </div>
                    </CardContent>
                  </Card>
                );
              })}
            </div>
          </TabsContent>

          <TabsContent value="addShop">
            <Card className="rounded-3xl border-0 shadow-md">
              <CardHeader>
                <CardTitle>เพิ่มข้อมูลร้านค้า</CardTitle>
              </CardHeader>
              <CardContent className="grid md:grid-cols-2 gap-4">
                <Input placeholder="ชื่อร้าน" value={shopForm.name} onChange={(e) => setShopForm({ ...shopForm, name: e.target.value })} className="rounded-2xl" />
                <Input placeholder="เบอร์โทรร้าน" value={shopForm.phone} onChange={(e) => setShopForm({ ...shopForm, phone: e.target.value })} className="rounded-2xl" />
                <Input placeholder="ชื่อเจ้าของร้าน" value={shopForm.ownerName} onChange={(e) => setShopForm({ ...shopForm, ownerName: e.target.value })} className="rounded-2xl" />
                <Input placeholder="ที่อยู่ร้าน" value={shopForm.address} onChange={(e) => setShopForm({ ...shopForm, address: e.target.value })} className="rounded-2xl" />
                <div className="md:col-span-2">
                  <Textarea placeholder="หมายเหตุ" value={shopForm.note} onChange={(e) => setShopForm({ ...shopForm, note: e.target.value })} className="rounded-2xl" />
                </div>
                <ImageUpload label="รูปบัตรประชาชนเจ้าของร้าน" preview={shopForm.ownerIdCardImage} onChange={(value) => setShopForm({ ...shopForm, ownerIdCardImage: value })} />
                <ImageUpload label="รูปสัญญาร้านค้า" preview={shopForm.contractImage} onChange={(value) => setShopForm({ ...shopForm, contractImage: value })} />
                <div className="md:col-span-2 flex justify-end">
                  <Button className="rounded-2xl bg-pink-500 hover:bg-pink-600" onClick={addShop}><Plus className="w-4 h-4 mr-2" /> บันทึกร้านค้า</Button>
                </div>
              </CardContent>
            </Card>
          </TabsContent>

          <TabsContent value="addCustomer" className="space-y-4">
            <Card className="rounded-3xl border-0 shadow-md">
              <CardHeader>
                <CardTitle>เพิ่มข้อมูลลูกค้า</CardTitle>
              </CardHeader>
              <CardContent className="grid md:grid-cols-2 gap-4">
                <Input placeholder="ชื่อ-นามสกุล" value={customerForm.fullName} onChange={(e) => setCustomerForm({ ...customerForm, fullName: e.target.value })} className="rounded-2xl" />
                <Input placeholder="เบอร์โทร" value={customerForm.phone} onChange={(e) => setCustomerForm({ ...customerForm, phone: e.target.value })} className="rounded-2xl" />
                <Input placeholder="ที่อยู่" value={customerForm.address} onChange={(e) => setCustomerForm({ ...customerForm, address: e.target.value })} className="rounded-2xl" />
                <Input placeholder="สินค้า" value={customerForm.product} onChange={(e) => setCustomerForm({ ...customerForm, product: e.target.value })} className="rounded-2xl" />
                <Input placeholder="เลขสัญญา" value={customerForm.contractNo} onChange={(e) => setCustomerForm({ ...customerForm, contractNo: e.target.value })} className="rounded-2xl" />
                <Select value={customerForm.shopId} onValueChange={(value) => setCustomerForm({ ...customerForm, shopId: value })}>
                  <SelectTrigger className="rounded-2xl">
                    <SelectValue placeholder="เลือกร้านค้า" />
                  </SelectTrigger>
                  <SelectContent>
                    {shops.map((s) => (
                      <SelectItem key={s.id} value={s.id}>{s.name}</SelectItem>
                    ))}
                  </SelectContent>
                </Select>
                <div className="md:col-span-2">
                  <Textarea placeholder="หมายเหตุ" value={customerForm.note} onChange={(e) => setCustomerForm({ ...customerForm, note: e.target.value })} className="rounded-2xl" />
                </div>
                <ImageUpload label="รูปบัตรประชาชนลูกค้า" preview={customerForm.nationalIdImage} onChange={(value) => setCustomerForm({ ...customerForm, nationalIdImage: value })} />
                <ImageUpload label="รูปสัญญาลูกค้า" preview={customerForm.contractImage} onChange={(value) => setCustomerForm({ ...customerForm, contractImage: value })} />
                <div className="md:col-span-2 flex justify-end">
                  <Button className="rounded-2xl bg-pink-500 hover:bg-pink-600" onClick={addCustomer}><Plus className="w-4 h-4 mr-2" /> บันทึกลูกค้า</Button>
                </div>
              </CardContent>
            </Card>

            <Card className="rounded-3xl border-0 shadow-md">
              <CardHeader>
                <CardTitle>เพิ่มสลิปให้ลูกค้า</CardTitle>
              </CardHeader>
              <CardContent className="grid md:grid-cols-2 gap-4">
                <Select value={slipForm.customerId} onValueChange={(value) => setSlipForm({ ...slipForm, customerId: value })}>
                  <SelectTrigger className="rounded-2xl">
                    <SelectValue placeholder="เลือกลูกค้า" />
                  </SelectTrigger>
                  <SelectContent>
                    {customers.map((c) => (
                      <SelectItem key={c.id} value={c.id}>{c.fullName} - {c.phone}</SelectItem>
                    ))}
                  </SelectContent>
                </Select>
                <Input type="date" value={slipForm.date} onChange={(e) => setSlipForm({ ...slipForm, date: e.target.value })} className="rounded-2xl" />
                <Input placeholder="จำนวนเงิน" value={slipForm.amount} onChange={(e) => setSlipForm({ ...slipForm, amount: e.target.value })} className="rounded-2xl" />
                <Input placeholder="หมายเหตุ" value={slipForm.note} onChange={(e) => setSlipForm({ ...slipForm, note: e.target.value })} className="rounded-2xl" />
                <div className="md:col-span-2">
                  <ImageUpload label="รูปสลิปโอนเงิน" preview={slipForm.image} onChange={(value) => setSlipForm({ ...slipForm, image: value })} />
                </div>
                <div className="md:col-span-2 flex justify-end">
                  <Button className="rounded-2xl bg-green-500 hover:bg-green-600" onClick={addSlip}><Plus className="w-4 h-4 mr-2" /> บันทึกสลิป</Button>
                </div>
              </CardContent>
            </Card>
          </TabsContent>
        </Tabs>
      </div>
    </div>
  );
}
