```react
import React, { useState, useRef, useEffect } from 'react';
import { Upload, Download, Crop, Image as ImageIcon, CheckCircle2 } from 'lucide-react';

export default function App() {
  const [imageSrc, setImageSrc] = useState(null);
  const [activeId, setActiveId] = useState('camisa');
  const [toast, setToast] = useState({ show: false, msg: '' });
  
  const imageRef = useRef(null);
  const containerRef = useRef(null);

  // Configuração inicial das caixas de recorte
  const [boxes, setBoxes] = useState({
    camisa: { id: 'camisa', color: '#f43f5e', label: 'Camisa', x: 10, y: 5, w: 80, h: 42 },
    bermuda: { id: 'bermuda', color: '#3b82f6', label: 'Bermuda', x: 15, y: 43, w: 75, h: 50 },
    bag: { id: 'bag', color: '#10b981', label: 'Bag', x: 20, y: 22, w: 30, h: 30 },
    chinelo: { id: 'chinelo', color: '#f59e0b', label: 'Calçado', x: 0, y: 46, w: 32, h: 32 },
    oculos: { id: 'oculos', color: '#d946ef', label: 'Acessório', x: 65, y: 40, w: 20, h: 10 }
  });

  const showToast = (msg) => {
    setToast({ show: true, msg });
    setTimeout(() => setToast({ show: false, msg: '' }), 3000);
  };

  const handleFileUpload = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = (event) => {
        setImageSrc(event.target.result);
        showToast('Foto carregada com sucesso!');
      };
      reader.readAsDataURL(file);
    }
  };

  // Lógica de arrastar e redimensionar adaptada para Mobile/Touch e Rato
  const handlePointerDown = (e, id, isResize = false) => {
    e.preventDefault();
    e.stopPropagation();
    setActiveId(id);

    const startX = e.clientX || (e.touches && e.touches[0].clientX);
    const startY = e.clientY || (e.touches && e.touches[0].clientY);
    const startBox = { ...boxes[id] };
    const container = containerRef.current.getBoundingClientRect();

    const handlePointerMove = (moveEvent) => {
      moveEvent.preventDefault();
      const currentX = moveEvent.clientX || (moveEvent.touches && moveEvent.touches[0].clientX);
      const currentY = moveEvent.clientY || (moveEvent.touches && moveEvent.touches[0].clientY);

      const deltaX = ((currentX - startX) / container.width) * 100;
      const deltaY = ((currentY - startY) / container.height) * 100;

      setBoxes(prev => {
        const newBoxes = { ...prev };
        const box = { ...startBox };

        if (isResize) {
          box.w = Math.max(5, Math.min(100 - box.x, startBox.w + deltaX));
          box.h = Math.max(5, Math.min(100 - box.y, startBox.h + deltaY));
        } else {
          box.x = Math.max(0, Math.min(100 - box.w, startBox.x + deltaX));
          box.y = Math.max(0, Math.min(100 - box.h, startBox.y + deltaY));
        }

        newBoxes[id] = box;
        return newBoxes;
      });
    };

    const handlePointerUp = () => {
      document.removeEventListener('mousemove', handlePointerMove);
      document.removeEventListener('touchmove', handlePointerMove);
      document.removeEventListener('mouseup', handlePointerUp);
      document.removeEventListener('touchend', handlePointerUp);
    };

    document.addEventListener('mousemove', handlePointerMove, { passive: false });
    document.addEventListener('touchmove', handlePointerMove, { passive: false });
    document.addEventListener('mouseup', handlePointerUp);
    document.addEventListener('touchend', handlePointerUp);
  };

  // Função para recortar com qualidade máxima (resolução original da foto)
  const downloadCrop = (id) => {
    if (!imageRef.current) return;
    
    const box = boxes[id];
    const img = imageRef.current;
    const canvas = document.createElement('canvas');
    const ctx = canvas.getContext('2d');

    // Mapeia a percentagem da caixa para os pixeis reais da imagem original (Qualidade HD)
    const scaleX = img.naturalWidth / 100;
    const scaleY = img.naturalHeight / 100;

    canvas.width = box.w * scaleX;
    canvas.height = box.h * scaleY;

    ctx.drawImage(
      img,
      box.x * scaleX, box.y * scaleY, canvas.width, canvas.height,
      0, 0, canvas.width, canvas.height
    );

    const link = document.createElement('a');
    link.download = `fluxo_${id}_hq.png`;
    link.href = canvas.toDataURL('image/png', 1.0);
    link.click();
    showToast(`Download de ${box.label} iniciado!`);
  };

  const downloadAll = () => {
    Object.keys(boxes).forEach((id, index) => {
      setTimeout(() => downloadCrop(id), index * 500);
    });
  };

  return (
    <div className="min-h-screen bg-neutral-950 text-neutral-100 font-sans selection:bg-amber-500 selection:text-neutral-950 pb-20">
      {/* Header */}
      <header className="border-b border-neutral-900 bg-neutral-950/80 backdrop-blur sticky top-0 z-50 px-4 py-4">
        <div className="max-w-7xl mx-auto flex items-center gap-3">
          <div className="bg-gradient-to-tr from-amber-500 to-orange-600 p-2 rounded-xl text-neutral-950">
            <Crop size={24} strokeWidth={2.5} />
          </div>
          <div>
            <h1 className="text-lg font-extrabold tracking-tight bg-gradient-to-r from-neutral-100 to-neutral-400 bg-clip-text text-transparent">FLUXO OUTLET</h1>
            <p className="text-xs text-neutral-500 font-medium">Estúdio de Recorte HD</p>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto p-4 grid grid-cols-1 lg:grid-cols-12 gap-8 mt-4">
        
        {/* Área Esquerda - Imagem e Upload */}
        <section className="lg:col-span-7 flex flex-col gap-4">
          {!imageSrc ? (
            <div className="border-2 border-dashed border-neutral-800 bg-neutral-900/30 rounded-2xl p-12 text-center relative flex flex-col items-center justify-center min-h-[400px]">
              <input 
                type="file" 
                accept="image/png, image/jpeg, image/heic" 
                onChange={handleFileUpload}
                className="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
              />
              <Upload size={48} className="text-neutral-500 mb-4" />
              <p className="text-lg font-bold">Toque aqui para enviar a foto</p>
              <p className="text-sm text-neutral-500 mt-2">Usa a foto original para máxima qualidade</p>
            </div>
          ) : (
            <div className="bg-neutral-900/40 border border-neutral-900 rounded-2xl p-2 flex flex-col items-center relative overflow-hidden">
              <div 
                ref={containerRef}
                className="relative inline-block w-full max-w-md select-none touch-none"
              >
                <img 
                  ref={imageRef}
                  src={imageSrc} 
                  alt="Kit Original" 
                  className="w-full h-auto rounded-lg pointer-events-none"
                />
                
                {/* Caixas de Recorte */}
                {Object.values(boxes).map((box) => (
                  <div
                    key={box.id}
                    onMouseDown={(e) => handlePointerDown(e, box.id)}
                    onTouchStart={(e) => handlePointerDown(e, box.id)}
                    className={`absolute cursor-move border-2 ${activeId === box.id ? 'z-30 shadow-[0_0_15px_rgba(0,0,0,0.5)]' : 'z-10'}`}
                    style={{
                      left: `${box.x}%`, top: `${box.y}%`, width: `${box.w}%`, height: `${box.h}%`,
                      borderColor: box.color,
                      backgroundColor: activeId === box.id ? `${box.color}20` : 'transparent'
                    }}
                  >
                    <div 
                      className="absolute -top-6 left-[-2px] text-[10px] font-bold px-2 py-0.5 rounded-t text-white uppercase"
                      style={{ backgroundColor: box.color }}
                    >
                      {box.label}
                    </div>
                    {/* Redimensionador */}
                    <div
                      onMouseDown={(e) => handlePointerDown(e, box.id, true)}
                      onTouchStart={(e) => handlePointerDown(e, box.id, true)}
                      className="absolute bottom-[-6px] right-[-6px] w-6 h-6 cursor-se-resize flex items-center justify-center"
                    >
                      <div className="w-3 h-3 rounded-full border-2 border-white" style={{ backgroundColor: box.color }} />
                    </div>
                  </div>
                ))}
              </div>
            </div>
          )}
        </section>

        {/* Área Direita - Controlos e Download */}
        <section className="lg:col-span-5 flex flex-col gap-4">
          <div className="bg-neutral-900/50 border border-neutral-900 rounded-2xl p-5">
            <h2 className="text-base font-bold text-neutral-200 mb-4">Peças para Extração</h2>
            
            <div className="flex flex-col gap-3">
              {Object.values(boxes).map((box) => (
                <div 
                  key={box.id}
                  onClick={() => setActiveId(box.id)}
                  className={`flex items-center justify-between p-3 rounded-xl border transition-all cursor-pointer ${activeId === box.id ? 'border-amber-500/50 bg-neutral-900/80' : 'border-neutral-800 bg-neutral-950/50'}`}
                >
                  <div className="flex items-center gap-3">
                    <span className="w-3 h-3 rounded-full" style={{ backgroundColor: box.color }}></span>
                    <span className="text-sm font-bold" style={{ color: box.color }}>{box.label}</span>
                  </div>
                  <button 
                    onClick={(e) => { e.stopPropagation(); downloadCrop(box.id); }}
                    className="bg-neutral-800 hover:bg-neutral-700 text-neutral-200 p-2 rounded-lg transition-colors flex items-center gap-2 text-xs font-semibold"
                  >
                    <Download size={14} /> Baixar
                  </button>
                </div>
              ))}
            </div>

            <button 
              onClick={downloadAll}
              disabled={!imageSrc}
              className="mt-6 w-full bg-gradient-to-r from-amber-500 to-orange-500 text-neutral-950 font-extrabold py-4 px-4 rounded-xl shadow-lg shadow-orange-500/10 flex items-center justify-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
            >
              <Download size={20} strokeWidth={2.5} />
              Salvar Todos os Recortes (HD)
            </button>
          </div>
        </section>
      </main>

      {/* Toast Notification */}
      <div className={`fixed bottom-5 right-5 left-5 md:left-auto z-[99] bg-emerald-500 text-neutral-950 px-4 py-3 rounded-xl shadow-2xl transition-all duration-300 flex items-center gap-3 font-bold text-sm ${toast.show ? 'translate-y-0 opacity-100' : 'translate-y-20 opacity-0 pointer-events-none'}`}>
        <CheckCircle2 size={20} />
        {toast.msg}
      </div>
    </div>
  );
}


```
