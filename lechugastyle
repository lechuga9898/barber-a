import { useState } from "react";

export default function BarberiaPage() {
  const [nombre, setNombre] = useState("");
  const [telefono, setTelefono] = useState("");
  const [fecha, setFecha] = useState("");
  const [servicio, setServicio] = useState("Corte Clásico");

  const mensaje = `Hola LECHUGA STYLE ✂️%0A%0AQuiero agendar una cita.%0A%0A👤 Nombre: ${nombre}%0A📞 Teléfono: ${telefono}%0A📅 Fecha: ${fecha}%0A💈 Servicio: ${servicio}`;

  const whatsappLink = `https://wa.me/523344300123?text=${mensaje}`;
  return (
    <div className="min-h-screen bg-gradient-to-b from-black via-gray-950 to-black text-white font-sans">
      {/* Navbar */}
      <nav className="flex items-center justify-between px-8 py-5 border-b border-gray-800">
        <h1 className="text-2xl font-bold tracking-widest">LECHUGA STYLE</h1>
        <div className="space-x-6 text-sm md:text-base">
          <a href="#inicio" className="hover:text-gray-400">Inicio</a>
          <a href="#servicios" className="hover:text-gray-400">Servicios</a>
          <a href="#galeria" className="hover:text-gray-400">Galería</a>
          <a href="#contacto" className="hover:text-gray-400">Contacto</a>
        </div>
      </nav>

      {/* Hero */}
      <section
        id="inicio"
        className="flex flex-col items-center justify-center text-center px-6 py-28 bg-gradient-to-b from-yellow-500/20 via-black to-black"
      >
        <h2 className="text-5xl md:text-7xl font-extrabold mb-6">
          LECHUGA STYLE
        </h2>
        <p className="max-w-2xl text-gray-300 text-lg md:text-xl mb-8">
          Cortes urbanos, fades perfectos y estilo elegante para que siempre salgas con flow y presencia.
        </p>

        <div className="flex gap-4 flex-wrap justify-center">
          <button className="bg-yellow-400 text-black px-6 py-3 rounded-2xl font-semibold hover:scale-105 transition">
            Agendar Cita
          </button>
          <button className="border border-yellow-400 text-yellow-400 px-6 py-3 rounded-2xl hover:bg-yellow-400 hover:text-black transition">
            Ver Servicios
          </button>
        </div>
      </section>

      {/* Servicios */}
      <section id="servicios" className="px-8 py-20 bg-gray-950">
        <h3 className="text-4xl font-bold text-center mb-14">Servicios</h3>

        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <div className="bg-gradient-to-br from-gray-900 to-gray-800 border border-yellow-400/20 p-8 rounded-3xl shadow-2xl hover:scale-105 transition">
            <h4 className="text-2xl font-bold mb-4">Corte Clásico</h4>
            <p className="text-gray-400 mb-6">
              Corte limpio y elegante adaptado a tu estilo.
            </p>
            <span className="text-3xl font-bold">$120</span>
          </div>

          <div className="bg-gradient-to-br from-gray-900 to-gray-800 border border-yellow-400/20 p-8 rounded-3xl shadow-2xl hover:scale-105 transition">
            <h4 className="text-2xl font-bold mb-4">Fade Moderno</h4>
            <p className="text-gray-400 mb-6">
              Degradados profesionales y acabados premium.
            </p>
            <span className="text-3xl font-bold">$180</span>
          </div>

          <div className="bg-gradient-to-br from-gray-900 to-gray-800 border border-yellow-400/20 p-8 rounded-3xl shadow-2xl hover:scale-105 transition">
            <h4 className="text-2xl font-bold mb-4">Barba + Corte</h4>
            <p className="text-gray-400 mb-6">
              Perfilado completo para verte al 100.
            </p>
            <span className="text-3xl font-bold">$250</span>
          </div>
        </div>
      </section>

      {/* Galería */}
      <section id="galeria" className="px-8 py-20 bg-black">
        <h3 className="text-4xl font-bold text-center mb-14">Nuestros Cortes</h3>

        <div className="grid md:grid-cols-3 gap-6 max-w-6xl mx-auto">
          <div className="h-64 bg-gray-800 rounded-3xl flex items-center justify-center text-gray-400 text-xl">
            Foto 1
          </div>

          <div className="h-64 bg-gray-800 rounded-3xl flex items-center justify-center text-gray-400 text-xl">
            Foto 2
          </div>

          <div className="h-64 bg-gray-800 rounded-3xl flex items-center justify-center text-gray-400 text-xl">
            Foto 3
          </div>
        </div>
      </section>

      {/* Contacto */}
      <section id="contacto" className="px-8 py-20 bg-gray-950 text-center">
        <h3 className="text-4xl font-bold mb-6">Agenda tu cita</h3>
        <p className="text-gray-400 mb-8">
          Contáctanos por WhatsApp o agenda tu cita en línea.
        </p>

        <div className="mb-10 bg-black/30 border border-yellow-400/20 rounded-3xl p-6 max-w-2xl mx-auto">
          <h4 className="text-2xl font-bold mb-4 text-yellow-400">Horarios</h4>

          <div className="space-y-2 text-gray-300 text-lg">
            <p>🕒 Lunes a Viernes: 3:30 PM - 9:00 PM</p>
            <p>🕒 Sábados: 12:00 PM - 9:00 PM</p>
            <p>📅 Domingos: Solo con cita</p>
          </div>
        </div>

        <div className="max-w-xl mx-auto bg-black/40 border border-yellow-400/20 rounded-3xl p-8 shadow-2xl flex flex-col gap-6 items-center">
          <form className="w-full flex flex-col gap-4">
            <input
              type="text"
              placeholder="Tu nombre"
              value={nombre}
              onChange={(e) => setNombre(e.target.value)}
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-700 outline-none focus:border-yellow-400"
            />

            <input
              type="tel"
              placeholder="Tu teléfono"
              value={telefono}
              onChange={(e) => setTelefono(e.target.value)}
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-700 outline-none focus:border-yellow-400"
            />

            <input
              type="date"
              value={fecha}
              onChange={(e) => setFecha(e.target.value)}
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-700 outline-none focus:border-yellow-400"
            />

            <select
              value={servicio}
              onChange={(e) => setServicio(e.target.value)}
              className="w-full p-4 rounded-2xl bg-gray-900 border border-gray-700 outline-none focus:border-yellow-400"
            >
              <option>Selecciona un servicio</option>
              <option>Corte Clásico</option>
              <option>Fade Moderno</option>
              <option>Barba + Corte</option>
            </select>

            <a
              href={whatsappLink}
              className="bg-yellow-400 text-black px-8 py-4 rounded-2xl font-bold text-center hover:scale-105 transition"
            >
              Agendar por WhatsApp
            </a>
          </form>

          <p className="text-gray-500">📍 Privada de la Soledad 100, Corral de Barrancos</p>
          <p className="text-gray-500">📞 +52 3344300123</p>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-gray-800 text-center py-6 text-gray-500">
        © 2026 LECHUGA STYLE - Todos los derechos reservados.
      </footer>
    </div>
  );
}
