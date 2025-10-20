// src/MetricsServer.java
import com.sun.net.httpserver.*;
import java.io.*;
import java.net.*;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.concurrent.*;

/**
 * MetricsServer
 * - Simple HTTP server exposing collected metrics as JSON on /metrics
 */
public class MetricsServer {
    private final Map<String, Double> gauges = new ConcurrentHashMap<>();

    public void start(int port) throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(port), 0);
        server.createContext("/metrics", this::handleMetrics);
        server.setExecutor(Executors.newCachedThreadPool());
        server.start();
        System.out.println("Metrics server listening on " + port);
    }

    private void handleMetrics(HttpExchange ex) {
        try {
            String resp = toJson(gauges);
            byte[] b = resp.getBytes(StandardCharsets.UTF_8);
            ex.getResponseHeaders().set("Content-Type", "application/json");
            ex.sendResponseHeaders(200, b.length);
            try (OutputStream os = ex.getResponseBody()) { os.write(b); }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private String toJson(Map<String, Double> map) {
        StringBuilder sb = new StringBuilder("{");
        boolean first=true;
        for (Map.Entry<String, Double> e: map.entrySet()) {
            if (!first) sb.append(",");
            sb.append("\"").append(e.getKey()).append("\":").append(e.getValue());
            first=false;
        }
        sb.append("}");
        return sb.toString();
    }

    // demo
    public static void main(String[] args) throws Exception {
        MetricsServer ms = new MetricsServer();
        // update metrics periodically
        Executors.newSingleThreadScheduledExecutor().scheduleAtFixedRate(() -> {
            ms.gauges.put("requests_per_sec", Math.random() * 100);
            ms.gauges.put("active_users", (double)(int)(Math.random()*1000));
        }, 0, 1, TimeUnit.SECONDS);
        ms.start(8080);
    }
}
