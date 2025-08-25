import React, { useState } from "react";

export default function App() {
  const laptops = {
    Dell: [
      {
        id: 1,
        name: "Dell Latitude 7400 (Black, Touch)",
        price: 2700,
        specs: "Core i5, 8th Gen @1.60-1.90GHz, 256GB SSD, 8GB RAM, Touchscreen, Keyboard Light, Type C, HDMI, SD Card, 13.3 inches",
        images: [
          "https://images.pexels.com/photos/1181266/pexels-photo-1181266.jpeg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      {
        id: 2,
        name: "Dell Latitude 7400 (Ash, Touch)",
        price: 2600,
        specs: "Core i5, 8th Gen @1.60-1.90GHz, 256GB SSD, 8GB RAM, Touchscreen, Keyboard Light, Face ID, Fingerprint, Type C, HDMI, SD Card, 13.3 inches",
        images: [
          "https://images.pexels.com/photos/18105/pexels-photo.jpg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      {
        id: 3,
        name: "Dell Latitude 7400 (Black, Non-Touch)",
        price: 2500,
        specs: "Core i5, 8th Gen @1.60-1.90GHz, 256GB SSD, 8GB RAM, Keyboard Light, Type C, HDMI, SD Card, 13.3 inches",
        images: [
          "https://images.pexels.com/photos/1181266/pexels-photo-1181266.jpeg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      {
        id: 4,
        name: "Dell Latitude 7400 (Ash, Non-Touch)",
        price: 2600,
        specs: "Core i5, 8th Gen @1.60-1.90GHz, 256GB SSD, 8GB RAM, Keyboard Light, Face ID, Fingerprint, Type C, HDMI, SD Card, 13.3 inches",
        images: [
          "https://images.pexels.com/photos/18105/pexels-photo.jpg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      // Add more Dell laptops as per your inventory...
    ],
    HP: [
      {
        id: 101,
        name: "HP EliteBook 840 G6",
        price: 3300,
        specs: "Core i7, 8th Gen @1.90-2.11GHz, 256GB SSD, 8GB RAM, 14 inches, Fingerprint Sensor, Type C, HDMI",
        images: [
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/1181266/pexels-photo-1181266.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      {
        id: 102,
        name: "HP ProBook 430 G5 (Core i7, 8th Gen)",
        price: 3200,
        specs: "Core i7, 8th Gen @1.80GHz (8 CPUs) ~2.0GHz, 256GB SSD, 8GB RAM, 14 inches",
        images: [
          "https://images.pexels.com/photos/1181266/pexels-photo-1181266.jpeg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      {
        id: 103,
        name: "HP EliteBook x360 830 G6",
        price: 3500,
        specs: "Core i5, 8th Gen @1.60GHz, 256GB SSD, 8GB RAM, Touchscreen, Keyboard Light, Face ID, Type C, 360 Convertible, SIM Slot, Fingerprint, 13.3 inches",
        images: [
          "https://images.pexels.com/photos/18105/pexels-photo.jpg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      
    ],
    Lenovo: [
      {
        id: 201,
        name: "Lenovo ThinkPad T460s",
        price: 2300,
        specs: "Core i5, 6th Gen @2.40-2.50GHz, 256GB SSD, 8-12GB RAM, 14 inches, 180° Convertible, Fingerprint, Keyboard Light, HDMI",
        images: [
          "https://images.pexels.com/photos/18105/pexels-photo.jpg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      {
        id: 202,
        name: "Lenovo ThinkPad T470s",
        price: 2300,
        specs: "Core i5, 6th Gen @2.40-2.50GHz, 256GB SSD, 8-12GB RAM, 14 inches, 180° Convertible, Fingerprint, Keyboard Light, Touchscreen",
        images: [
          "https://images.pexels.com/photos/374074/pexels-photo-374074.jpeg?auto=compress&cs=tinysrgb&w=600",
          "https://images.pexels.com/photos/1181266/pexels-photo-1181266.jpeg?auto=compress&cs=tinysrgb&w=600",
        ],
      },
      // Add remaining Lenovo laptops similarly up to your full inventory (T460s, T470s, etc.)
    ],
  };

  const [selectedImage, setSelectedImage] = useState({});

  const formatPrice = (price) => {
    return new Intl.NumberFormat("en-GH", {
      style: "currency",
      currency: "GHS",
      minimumFractionDigits: 0,
    }).format(price);
  };

  return (
    <div className="min-h-screen bg-gray-100">
      {/* Navbar */}
      <nav className="fixed top-0 left-0 w-full bg-blue-700 text-white shadow-lg z-50">
        <div className="container mx-auto flex justify-between items-center py-4 px-6">
          <h1 className="text-2xl font-bold">USA Laptops Dubai</h1>
          <ul className="flex space-x-6">
            <li><a href="#home" className="hover:text-yellow-300">Home</a></li>
            <li><a href="#products" className="hover:text-yellow-300">Products</a></li>
            <li><a href="#about" className="hover:text-yellow-300">About</a></li>
            <li><a href="#contact" className="hover:text-yellow-300">Contact</a></li>
          </ul>
        </div>
      </nav>

      {/* Hero Section */}
      <section
        id="home"
        className="h-screen flex flex-col justify-center items-center bg-cover bg-center text-white"
        style={{ backgroundImage: "url('https://images.pexels.com/photos/1181266/pexels-photo-1181266.jpeg?auto=compress&cs=tinysrgb&w=1200')" }}
      >
        <h2 className="text-5xl font-bold mb-4">Powerful Laptops, Shipped Worldwide</h2>
        <p className="text-lg mb-6">Get the best laptops from Dubai, delivered to your doorstep</p>
        <a
          href="#products"
          className="px-6 py-3 bg-yellow-400 text-blue-900 font-semibold rounded-lg shadow hover:bg-yellow-500"
        >
          Shop Now
        </a>
      </section>

      {/* Products Section */}
      <section id="products" className="py-16 bg-white">
        <div className="container mx-auto text-center">
          <h2 className="text-4xl font-bold mb-8">Our Laptops</h2>
          {Object.keys(laptops).map((brand) => (
            <div key={brand} className="mb-12">
              <h3 className="text-3xl font-bold mb-6">{brand} Laptops</h3>
              <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-8">
                {laptops[brand].map((laptop) => (
                  <div key={laptop.id} className="bg-gray-100 p-6 rounded-xl shadow hover:shadow-xl transition">
                    <img
                      src={selectedImage[laptop.id] || laptop.images[0]}
                      alt={laptop.name}
                      className="w-full h-40 object-cover rounded-lg mb-4"
                    />
                    <h4 className="text-xl font-semibold mb-2">{laptop.name}</h4>
                    <p className="text-sm mb-2">{laptop.specs}</p>
                    <p className="text-lg font-bold text-blue-700">{formatPrice(laptop.price)}</p>
                    <div className="flex justify-center mt-3 space-x-2">
                      {laptop.images.map((img, index) => (
                        <img
                          key={index}
                          src={img}
                          alt={`thumb-${index}`}
                          className="w-12 h-12 object-cover rounded cursor-pointer border-2 border-gray-300 hover:border-blue-500"
                          onClick={() => setSelectedImage({ ...selectedImage, [laptop.id]: img })}
                        />
                      ))}
                    </div>
                  </div>
                ))}
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* About Section */}
      <section id="about" className="py-16 bg-gray-100">
        <div className="container mx-auto text-center">
          <h2 className="text-4xl font-bold mb-4">About Us</h2>
          <p className="text-lg max-w-2xl mx-auto">
            USA Laptops Dubai is your trusted source for high-performance laptops at the best prices.
            We specialize in shipping laptops worldwide, ensuring quality and reliability.
          </p>
        </div>
      </section>

      {/* Contact Section */}
      <section id="contact" className="py-16 bg-white">
        <div className="container mx-auto text-center">
          <h2 className="text-4xl font-bold mb-4">Contact Us</h2>
          <p>Email: support@usalaptopsdubai.com</p>
          <p>Phone: +971 544 620 789</p>
          <p>Location: Dubai, UAE</p>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-blue-700 text-white py-6 text-center">
        <p>© 2025 USA Laptops Dubai. All rights reserved.</p>
      </footer>
    </div>
  );
}
